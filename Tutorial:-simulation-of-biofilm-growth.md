In this tutorial, we provide step-by-step instructions on how to use NUFEB for simulating a biofilm formation case and then visualising the result with Paraview.

### 1. Building NUFEB
Make sure you have cmake, git, gcc/g++, openmpi and Paraview installed on your system. For example, on Ubuntu:
<pre>
sudo apt update
sudo apt-get install cmake git-core g++ openmpi-bin openmpi-common libopenmpi-dev 
</pre>
on Centos:
<pre>
sudo yum update
sudo yum install cmake git gcc-c++ openmpi openmpi-devel
</pre>

Some Ubuntu systems also requires OpenGL to be installed manually:

<pre>
sudo apt-get install libglu1-mesa-dev freeglut3-dev mesa-common-dev
</pre>

For Paraview, we recommend you to download it from its website:
https://www.paraview.org/download.
The executable _paraview_ is located in _/ParaView-xxx/bin/_ directory.

Get NUFEB source code and submodules for its third-party libraries:
<pre>
git clone https://github.com/nufeb/NUFEB --recursive
</pre>

Build VTK library for visualising simulation result:
<pre>
cd NUFEB
cd thirdparty
./install-vtk.sh
</pre>
This installation will take a while (20-60 mins depending on your system) to complete.

Now, we can return to the main directory and build NUFEB software with the VTK support:
<pre>
cd ..
./install.sh --enable-vtk
</pre>
This step will generate an executable file named _lmp_mpi_ in _/NUFEB/lammps/src/_ directory.

### 2. Running simulation
Let's use the case _biofilm-het_ provided in _/NUFEB/examples/_ directory as an example. The model describes a biofilm formation scenario, where the biofilm is grown from 40 initial heterotrophs for 9 days. Extracellular Polymeric Substances (EPS) are also excreted from the heterotrophs during the growth. 

Note: the simulation takes about 5-10 mins to finish depending on your computer configuration. We also provide a simplified version _/NUFEB/examples/biofilm-simple_ with smaller domain and mesh size which takes less than 1 min to finish. The execution process for the two cases are identical.

To run the simulation, go to the case directory and run the executable by passing in the input file:
<pre>
cd examples/biofilm-het 
mpirun -np 4 lmp_mpi -in Inputscript-vtk.lammps
</pre>
or
<pre>
cd examples/biofilm-simple 
mpirun -np 4 lmp_mpi -in Inputscript-vtk.lammps
</pre>


here we are using 4 processors to run the simulation (_-np 4_), meaning that the computational domain is divided into four sub-domains. Each sub-domain is distributed on a different processor to run a partial (1/4) simulation. 

During the simulation, NUFEB will print pre-defined information on the screen such as time step, CPU time, number of microbes:

<img src="https://user-images.githubusercontent.com/3300735/58023620-214a8f00-7b08-11e9-917b-522518c14dfe.png" width="600">

In the meantime, microbe and grid information are frequently saved as VTK format (e.g, vtk, .vti, .vtr) in the case directory.

### 3. Visualising result
We use Paraview to read VTK output files and visualise the simulation result.

Open the VTK files in Paraview (_File → Open..._) by selecting each of the VTK filegroup:

<img src="https://user-images.githubusercontent.com/3300735/58014351-8eeac100-7af0-11e9-8a41-64be6bc2e5d0.png" width="600">

Click <img src="https://user-images.githubusercontent.com/3300735/58948667-877b1700-8782-11e9-92ed-e6ee4a99db69.png" width="80"> button in the _Properties_ panel to apply the files. Then, you should see the domain frame and initial particles in the _RenderView_ window, and you can use <img src="https://user-images.githubusercontent.com/3300735/58017924-58657400-7af9-11e9-9577-0c28b5a482c6.png" width="150"> buttons to view the animation:

<img src="https://user-images.githubusercontent.com/3300735/58016473-9eb8d400-7af5-11e9-8e1b-ef20da3ae1ea.png"
width="600">

At this point, particles are represented as points in Paraview. To illustrate them in sphere:
1. Select _atom\_\*_ item in the _Pipeline Browser_ (note that there are two items named _atom\_\*_, one is for bounding box, and the other is for particles. Make sure you choose the one for particles). 

2. Select _Filters → Alphabetical → Glyph_ or click on <img src="https://user-images.githubusercontent.com/3300735/58017424-1851c180-7af8-11e9-8d4d-11efe90d2cca.png" width="30"> button. This will create a new item named _Glyph1_ in the _Pipeline Browser_.

3. Select _Glyph1_ item in the _Pipeline Browser_. Then, in the _Properties_ panel: set _Glyph Type_ to "Sphere", set _Scale Array_ to "diameter", set the value in _Scale Factor_ to 1, and set _Glyph model_ to "All Points".

4. Click <img src="https://user-images.githubusercontent.com/3300735/58948667-877b1700-8782-11e9-92ed-e6ee4a99db69.png" width="80"> button and particles will be shown as spheres in their own sizes.

5. You can also set coloring scheme in the _Coloring_ section. For example, rendering particle based on their _type_, in this case, blue is for heterotrophs and red is for EPS:

<img src="https://user-images.githubusercontent.com/3300735/58022387-3ffb5680-7b05-11e9-8df1-485acfdcb56c.png" width = "600">

Next, we show how to visualise grid information which, in this case, is nutrient concentration field:
1. Select all the _grid\_x\_\*_ items in the _Pipeline Browser_ (_x_ is processor ID).

2. Select _Filters → Alphabetical → GroupDatasets_ or click on <img src="https://user-images.githubusercontent.com/3300735/58022855-4d651080-7b06-11e9-9486-d46dfc718006.png" width="30"> button
to group the items, then apply the change by clicking <img src="https://user-images.githubusercontent.com/3300735/58948667-877b1700-8782-11e9-92ed-e6ee4a99db69.png" width="80"> button.

3. Select one of the _GroupDatasets1_ items in the _Pipeline Browser_. Then, in the _Properties_ panel: set _Representation_ to "Surface", select any nutrient field you'd like to view in the _Coloring_ section, and adjust _Opacity_ (in some Paraview versions, you may need to select _Enable OSPRay_ to make opacity feature work). 

4. Click <img src="https://user-images.githubusercontent.com/3300735/58948667-877b1700-8782-11e9-92ed-e6ee4a99db69.png" width="80"> button and it will look like:

<img src="https://user-images.githubusercontent.com/3300735/58023229-31ae3a00-7b07-11e9-846e-7ab33f848036.png" width = "600">