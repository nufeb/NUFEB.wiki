In this tutorial we provide a step-by-step instruction on how to use NUFEB for simulating a biofilm formation case, and then visualising the result with Paraview.

### 1. Download and installation
Make sure you have git, gcc/g++ and openmpi installed on your system. For example, on Ubuntu:
<pre>
sudo apt-get install git-core g++ openmpi-bin openmpi-common
</pre>

Get NUFEB source code and submodules for its thirdparty libraries:
<pre>
git clone https://github.com/nufeb/NUFEB --recursive
</pre>

Then, we need to build vtk library for visualising simulation result:
<pre>
cd NUFEB
cd thirdparty
./install-vtk.sh
</pre>
This installation will take a while (20-60 mins depending on your system) to complete.

Now, we can return to the main directory and build NUFEB software with the vtk support:
<pre>
cd ..
./install-vtk.sh --enable-vtk
</pre>
This step will generate an executable file named _lmp_mpi_ in _/NUFEB/lammps/src/_ directory.

### 2. Running a simulation
Let's use the case _biofilm-monod_ provided in _/NUFEB/examples/_ directory as an example. The model describes a biofilm formation scenario, of which the biofilm will be grown from 40 initial heterotrophs for 9 days. Extracellular Polymeric Substances (EPS) are also excreted by the heterotrophs during the growth.

To run the simulation, go to the case directory and run the executable by passing in the input file:
<pre>
cd examples/biofilm-monod
mpirun -np 4 ../../lammps/src/./lmp_mpi -in Inputscript.lammps
</pre>
here we are using 4 processors to run the simulation (_-np 4_), meaning that the computational domain is divided into four sub-domains. Each sub-domain is distributed on a different processor to run a partial (1/4) simulation. 

