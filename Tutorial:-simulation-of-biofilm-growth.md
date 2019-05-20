In this tutorial, we provide step-by-step instruction on how to use NUFEB for simulating a biofilm formation case and then visualising the result with Paraview.

### 1. Building NUFEB
Make sure you have git, gcc/g++, openmpi and Paraview installed on your system. For example, on Ubuntu:
<pre>
sudo apt-get install git-core g++ openmpi-bin openmpi-common
</pre>
on Centos:
<pre>
sudo yum install git gcc-c++ openmpi
</pre>

For Paraview, we recommend to download it from its website:
https://www.paraview.org/download.
The executable _paraview_ is located in _/ParaView-xxx/bin/_ directory.

Get NUFEB source code and submodules for its third-party libraries:
<pre>
git clone https://github.com/nufeb/NUFEB --recursive
</pre>

Build vtk library for visualising simulation result:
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

### 2. Running simulation
Let's use the case _biofilm-monod_ provided in _/NUFEB/examples/_ directory as an example. The model describes a biofilm formation scenario, of which the biofilm is grown from 40 initial heterotrophs for 9 days. Extracellular Polymeric Substances (EPS) are also excreted by the heterotrophs during the growth.

To run the simulation, go to the case directory and run the executable by passing in the input file:
<pre>
cd examples/biofilm-monod
mpirun -np 4 ../../lammps/src/./lmp_mpi -in Inputscript.lammps
</pre>
here we are using 4 processors to run the simulation (_-np 4_), meaning that the computational domain is divided into four sub-domains. Each sub-domain is distributed on a different processor to run a partial (1/4) simulation. 

During the simulation, NUFEB will print pre-defined information on the screen such as time step, CPU time, number of microbes:

<img src="https://user-images.githubusercontent.com/3300735/57944990-8fa50c80-78d0-11e9-8ce6-e87b884d595d.png" width="600">

In the meantime, microbe and grid information are frequently saved as vtk format (e.g,.vtk, .vti, .vtr) in the case directory.

### 3. Visualising result
Paraview can be used to read vtk format and visualise the simulation result.

Open the vtk files in Paraview (_File → Open..._) by selecting each of the vtk file group:

<img src="https://user-images.githubusercontent.com/3300735/58014351-8eeac100-7af0-11e9-8a41-64be6bc2e5d0.png" width="600">

Click the _Apply_ button in the _Properties_ panel to apply the file. Then, you should see the domain frame and initial particles in the _RenderView_ window:

<img src="https://user-images.githubusercontent.com/3300735/58016473-9eb8d400-7af5-11e9-8e1b-ef20da3ae1ea.png"
width="600">

You can 