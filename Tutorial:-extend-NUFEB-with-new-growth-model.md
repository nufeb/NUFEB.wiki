This tutorial provides guidance on developing your own microbial system with new species types and their growth models. This requires some coding works to implement the growth equations into the NUFEB codebase. Before doing, make sure none of the growth model provided in NUFEB (fix bio/kinetics/monod) can be applied to your system.

### 1. Define system
Let's suppose the system contains two types of species named 'spec1' and 'spec2' . Both spec1 and spec2 utilise nutrient 'nut' for their growth, and the growth of spec2 is further inhibited by antibiotics ‘anti’. The corresponding ODEs are as follow:


<img src="https://nufeb.readthedocs.io/en/master/_images/math/bd4f57aa961c0a50c3cf245d9988232810d307a9.png" width="400">


where 

* μ<sub>max1</sub> and μ<sub>max2</sub> are the maximum growth rates of spec1 and spec2, respectively
* S<sub>nut</sub> and S<sub>anti</sub> are the concentrations of the nutrient and antibiotics, respectively
* Ks<sub>nut</sub> and Ks<sub>anti</sub> are the half-velocity constants of the nutrient and antibiotics, respectively
* Y<sub>spec1</sub> and Y<sub>spec2</sub> are the yield coefficients of the two species

### 2. Prepare input files

Having the system model defined, the next step is to prepare inputscript with the new species, nutrients and their parameters. It is always good to use existing NUFEB model file as template. Here we use the inputscript from examples/simple-growth which contains the basic processes for modelling microbial system, including microbial growth, division, nutrient transport and transform, atom-atom and atom-wall physical interactions. Make a copy of the folder with a different name, for example, 'mybiofilm'. 

Now we want to modify the inputs for the new system. Open the examples/mybiofilm/atom.in file and make change to all the sections related to the definitions and parameters of the new species types and nutrients, for example:

<img src="https://user-images.githubusercontent.com/3300735/143018591-159874ab-ae9f-4441-8962-0579a8827939.png" width="400">

Next, we need to add a few lines in examples/mybiofilm/inputscript.lammps for setting atom and group properties. We should also remove the fix eps_extract command as none of the species defined here can produce EPS particles.

<img src="https://user-images.githubusercontent.com/3300735/143021592-8eff872a-baad-4a82-98ac-544d1ceb9ec1.png" width="400">

### 3. Implement growth model 

NUFEB does not support customizing growth equations via inputscript, which means they have to be hard coded into the NUFEB codebase and reinstall the tool. To do that, we need to extend two source files: the header file src/USER-NUFEB/fix_bio_kinetics_monod.h and its implementation file src/USER-NUFEB/fix_bio_kinetics_monod.cpp

In src/USER-NUFEB/fix_bio_kinetics_monod.h, add the following lines at the end of variable declaration section. Here, variables "inut" and "ianti" are the indexes of the two nutrients defined in the inputscript.

<pre>
class FixKineticsMonod : public Fix {
  ....
  int inut, ianti;
  void growth_spec1(int, int);
  void growth_spec2(int, int);
  ....
}
</pre>

<img src="https://user-images.githubusercontent.com/3300735/143068861-8e744eea-fd3b-40e2-a64d-95757dc69648.png" width="400">

Then we need to edit several places in src/USER-NUFEB/fix_bio_kinetics_monod.cpp file:

* Define new species names (SPEC1, SPEC2) as enumeration:
<pre>
enum{HET, AOB, NOB, ANA, COM, EPS, DEAD, SPEC1, SPEC2};
</pre>

<img src="https://user-images.githubusercontent.com/3300735/143073718-8011bab2-bca7-477d-bc97-60e69496504a.png" width="500">

* Initialise nutrient and species indexes in init_param(). Note that the Strings passing to the function strcmp() (i.e, "nut", "anti", "spec1", "spec2") must be consistent with the species or nutrient names defined in the inputscript:

<pre>
void FixKineticsMonod::growth(double dt, int gflag) {
 ....
 else if (strcmp(bio->nuname[nu], "nut") == 0)
   inut = nu;
 else if (strcmp(bio->nuname[nu], "anti") == 0)
   ianti = nu;
 ....
 if (strcmp(bio->tname[i], "spec1") == 0) {
   species[i] = SPEC1;
 } else if (strcmp(bio->tname[i], "spec2") == 0) {
   species[i] = SPEC2;
 }
 ....
}
</pre>

<img src="https://user-images.githubusercontent.com/3300735/143073781-ed01bd7f-0910-4df8-a148-6be421fc15ec.png" width="800">

* Invoke growth functions 
<pre>
void FixKineticsMonod::growth(double dt, int gflag) {
 ....
 } else if (spec == SPEC1) {
   growth_spec1(i, grid);
 } else if (spec == SPEC2) {
   growth_spec2(i,grid);
 }
 ....
}
</pre>

<img src="https://user-images.githubusercontent.com/3300735/143073850-a773e7bc-a6c7-4d68-be54-50374aa71abb.png" width="600">

* Implementation of the growth functions:

<pre>
....
void FixKineticsMonod::growth_spec1(int i, int grid) {
  double r1 = mu[i] * (nus[inut][grid] / (ks[i][inut] + nus[inut][grid]));
  nur[inut][grid] += (-1/yield[i]) * r1 * xdensity[i][grid];
  growrate[i][0][grid] = r1;
}

void FixKineticsMonod::growth_spec2(int i, int grid) {
  double r1 = mu[i] * (nus[inut][grid] / (ks[i][inut] + nus[inut][grid])) * (ks[i][ianti] / (ks[i][ianti] + nus[ianti][grid]));
  nur[inut][grid] += (-1/yield[i]) * r1 * xdensity[i][grid];
  growrate[i][0][grid] = r1;
}
....
</pre>

where *mu[i]* and *yield[i]* are the maximum growth rate and yield constants of species type *i* (given in the inputscript).

*ks[i][ianti]* and *ks[i][inut]* are the Ks constants of species *i* w.r.t, nutrients "anti" and "nut", respectively (given in the inputscript).

*nus[inut][grid]* and *nur[ianti][grid]* are the local (grid) concentration and reaction rates (of "nut" or "anti").

*xdensity[i][grid]* is the local biomass density of species *i*

*growrate[i][0][grid]* is the local calculated growth rate of species *i*.

<img src="https://user-images.githubusercontent.com/3300735/143073866-9de4fbb0-eedb-4947-8904-bbd992652bdf.png" width="800">


### 4. Reinstall NUFEB

Finally, reinstall NUFEB to apply the change:
<pre>
cd /NUFEB
./install.sh
</pre>