In this tutorial, we demonstrate how to simulate and visualise a biofilm system with fluid dynamics. The simulation requires three solvers: 
1. NUFEB - for the simulation of biofilm formation and particle motion. 
2. OpenFoam - for the fluid flow simulation.
3. SediFoam - for the coupling between NUFEB and OpenFaom.

### 1. Installation

#### Downloading NUFEB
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

#### Building SediFoam
The current version of SediFoam is supported by OpenFoam 2.3.0, 2.3.x, 2.4.0. We recommend referring the website, for example, https://openfoamwiki.net/index.php/Installation/Linux/OpenFOAM-2.4.0/Ubuntu for installing OpenFoam 2.4.0 on any Linux distributions. 

Once the OpenFoam is install, we can build the SediFoam using the installation file:
<pre>
cd NUFEB
cd thirdparty
./install-sedifoam.sh
</pre>
Note that if you are using Centos, please replace the line "cat Make/options-ubuntu-openmpi >> Make/options" with "cat Make/options-linux-openmpi >> Make/options" in 
_install-sedifoam.sh_ file. 

Type the following command to check whether the build is successful:
<pre>
ls $FOAM_USER_APPBIN$
</pre>
an executable file named _lammpsFoam_ should be in the directory.

### 2. Running simulation
We consider the case _c1-deform-fixwall-0.4u_ provided in _/NUFEB/examples/PAPER-SOFTWARE_ directory as an example, which models a hydrodynamic biofilm. The model applies fluid flow (Uf = 0.4m/s) to a pre-grown biofilm that consists of heterotrophs and their EPS production. The pre-grown biofilm is generated from the case _c1-deform-growth_ in the same directory and read as a restart file.

To run the simulation, go to the case directory and run the _Allrun.sh_ script file:
<pre>
cd examples/PAPER-SOFTWARE/c1-deform-fixwall-0.4u
./Allrun.sh
</pre>
The simulation will take about 30mins to finish due to the complexity of the model. Once it finishes, type the following command to convert the simulation result into VTK format:
<pre>
foamToVTK
</pre>
The VTK files will be saved in _/VTK_ directory.

### 3. Visualising result
Now, we use Paraview to visualise the simulation result.

Open the VTK files in Paraview (_File → Open..._) by selecting two VTK filegroups:

1. the grid data _c1-deform-fixwall-0.4.vtk_ in _/VTK_ directory:


2. the particle data _cloud.vtk_ in xxx directory:

Then click the _Apply_ button 
