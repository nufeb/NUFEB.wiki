In this tutorial, we demonstrate how to simulate and visualise a biofilm system in a fluid environment. The simulation requires three solvers: 
1. NUFEB - for the simulation of biofilm formation and particle motion. 
2. OpenFoam - for the fluid flow simulation.
3. SediFoam - for the coupling between NUFEB and OpenFaom.

### 1. Installation

#### Downloading NUFEB
Make sure you have cmake, git, gcc/g++, openmpi and Paraview installed on your system. For example, on Ubuntu:
<pre>
sudo apt-get install cmake git-core g++ openmpi-bin openmpi-common libopenmpi-dev
</pre>
on Centos:
<pre>
sudo yum install cmake git gcc-c++ openmpi openmpi-devel
</pre>

We recommend you download the Paraview from its website:
https://www.paraview.org/download.
The executable _paraview_ is located in _/ParaView-xxx/bin/_ directory.

Get NUFEB source code and submodules for its third-party libraries:
<pre>
git clone https://github.com/nufeb/NUFEB --recursive
</pre>

#### Building SediFoam
The current version of SediFoam is supported by OpenFoam 2.3.0, 2.3.x, 2.4.0. You may refer the website https://openfoamwiki.net/index.php/Installation/Linux/OpenFOAM-2.4.0 for installing OpenFoam 2.4.0 on any Linux distributions. 

<!---**Note:** If you are using Ubuntu 19.x or Ubuntu 20.x, follow the OpenFoam installation guide for Ubuntu 18.04. The only change is in the Steps 8 and 9, set the values of WM_CC/WM_CXX with gcc-9/g++-9 since the default c/c++ compilers installed in the new Ubuntu releases is no longer 5.x:
<pre>
export WM_CC='gcc-9'
export WM_CXX='g++-9'
echo "alias of240='source \$HOME/OpenFOAM/OpenFOAM-2.4.0/etc/bashrc $FOAM_SETTINGS; export WM_CC=gcc-9; export WM_CXX=g++-9'" >> $HOME/.bashrc
</pre>
--->
Once OpenFoam is installed, we can build SediFoam using the installation file provided in _/NUFEB/thirdparty/_ directory:
<pre>
cd NUFEB
cd thirdparty
./install-sedifoam.sh
</pre>

Type the following command to check whether the build is successful:
<pre>
ls $FOAM_USER_APPBIN/
</pre>
an executable file named _lammpsFoam_ should be in the directory:

<img src="https://user-images.githubusercontent.com/3300735/58954242-8650e680-8790-11e9-943d-dd2f98a181f7.png"
width="400">

### 2. Running simulation
We consider the case _c1-deform-fixwall-0.6u_ provided in _/NUFEB/examples/PAPER-NUFEB-TOOL_ directory as an example, which models biofilm deformation and detachment in a fluid environment. The model applies fluid flow (Uf = 0.6m/s) to a pre-grown biofilm that consists of heterotrophs and their EPS production. The pre-grown biofilm is generated from the case _c1-deform-growth_ in the same directory and read as a restart file.

To run the simulation, go to the case directory and execute _AllrunParallel.sh_ script file:
<pre>
cd examples/PAPER-NUFEB-TOOL/c1-deform-fixwall-0.6u
./AllrunParallel.sh
</pre>
The simulation will run with 4 processes and take about 10 mins to finish due to the complexity of the model. Once it finishes, type the following commands to reconstruct a decomposed case and convert the result into VTK format:
<pre>
reconstructPar
foamToVTK
</pre>
The VTK files will be saved in _/VTK_ directory.

### 3. Visualising result
Now, we use Paraview to visualise the simulation result.

Open the VTK files in Paraview (_File → Open..._) by selecting two VTK filegroups:

1. the grid data _c1-deform-fixwall-0.6\_..vtk_ in _/VTK_ directory.
2. the particle data _defaultCloud\_..vtk_ in _VTK/lagrangian/defaultCloud_ directory.

Then click <img src="https://user-images.githubusercontent.com/3300735/58948667-877b1700-8782-11e9-92ed-e6ee4a99db69.png" width="80"> button:

<img src="https://user-images.githubusercontent.com/3300735/58950575-040ff480-8787-11e9-9be9-40b48a96e3f7.png"
width="400">

#### Visualising field
To visualise the field data:

1. Select _c1-deform-fixwall-0.6\_*_ item in the _Pipeline Browser_.

2. In the _Properties_ panel: set the field you'd like to view in _Coloring_ section (for example, velocity field _Ub_), and adjust _Opacity_ (in some Paraview versions, you may also need to select _Enable OSPRay_ to make opacity feature work). 

3. Click <img src="https://user-images.githubusercontent.com/3300735/58948667-877b1700-8782-11e9-92ed-e6ee4a99db69.png" width="80"> button. 

You can use <img src="https://user-images.githubusercontent.com/3300735/58017924-58657400-7af9-11e9-9577-0c28b5a482c6.png" width="150"> buttons to play with the simulation:

<img src="https://user-images.githubusercontent.com/3300735/58952062-ab425b00-878a-11e9-8229-30b2b0795ee7.png"
width="600">

#### Visualising particles
Next, we show how to visualise particle information:

1. Select _defaultCloud\_*_ item in the _Pipeline Browser_.

2. Select _Filters → Alphabetical → Glyph_ or click on <img src="https://user-images.githubusercontent.com/3300735/58017424-1851c180-7af8-11e9-8d4d-11efe90d2cca.png" width="30"> button. This will create a new item named _Glyph1_ in the _Pipeline Browser_.

3. Select _Glyph1_ item in the _Pipeline Browser_. Then, in the _Properties_ panel: set _Glyph Type_ to "Sphere", set _Scale Array_ to "d" (diameter), set the value in _Scale Factor_ to 1, set _Glyph model_ to "All Points".

4. Click <img src="https://user-images.githubusercontent.com/3300735/58948667-877b1700-8782-11e9-92ed-e6ee4a99db69.png" width="80"> button and particles will be shown as spheres in their own sizes.

5. You can also set coloring scheme in _Coloring_ section. For example, rendering particle based on their _type_, in this case, blue is for heterotrophs and red is for EPS:

<img src="https://user-images.githubusercontent.com/3300735/58952951-037a5c80-878d-11e9-94c4-a2d061b4c16b.png" width = "600">