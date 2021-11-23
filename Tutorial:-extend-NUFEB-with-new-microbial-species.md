This tutorial provides guidance on developing your own microbial system with new species types and their catabolic models. This requires some coding works to implement their unique growth equations into the NUFEB codebase. Before doing, make sure none of the growth model provided in NUFEB (fix nufeb/growth/*) can be used in your system.

### 1. Define system
Let's suppose your system contains two types of species named 'spec1' and 'spec2' . Both spec1 and spec2 utilise nutrient 'nut1' for their growth, and the growth of spec2 is further inhibited by antibiotics ‘anti’. The corresponding ODEs are as follow:


<img src="https://nufeb.readthedocs.io/en/master/_images/math/bd4f57aa961c0a50c3cf245d9988232810d307a9.png" width="400">


where 

* μ<sub>max1</sub> and μ<sub>max2</sub> are the maximum growth rates of spec1 and spec2, respectively
* S<sub>nut</sub> and S<sub>anti</sub> are the concentrations of the nutrient and antibiotics, respectively
* Ks<sub>nut</sub> and Ks<sub>anti</sub> are the half-velocity constants of the nutrient and antibiotics, respectively
* Y<sub>spec1</sub> and Y<sub>spec2</sub> are the yield coefficients of the two species

### 2. Prepare input files

Having the system model defined, the next step is to prepare an inputscript with the new species, nutrients and their parameters. It is always good to use existing NUFEB model file as template. Here we use the inputscript from examples/simple-growth which contains the basic processes for modelling microbial system, including microbial growth, division, nutrient transport and transform, atom-atom and atom-wall physical interactions. Make a copy of the folder with a different name, say 'mybiofilm'. 

Now we want to modify the inputs to the new system settings. First open the examples/mybiofilm/atom.in file and make change to all areas related to the definition and parameters of the new species types and nutrients, for example:

<img src="https://user-images.githubusercontent.com/3300735/143018591-159874ab-ae9f-4441-8962-0579a8827939.png" width="400">

