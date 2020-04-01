This section covers instructions on how to compile NUFEB and get started.

### 1. Pre-compilation instructions
Before compiling NUFEB, please make sure you have installed with the following pack-
ages depending upon the operating system used:
1. gcc/g++ (https://gcc.gnu.org/)
2. openmpi (https://www.open-mpi.org/)
3. git (https://git-scm.com/)
4. cmake (https://cmake.org/)

You can run the following commands to install the packages, 

On Ubuntu:
<pre>
sudo apt update
sudo apt-get install cmake git-core g++ openmpi-bin openmpi-common libopenmpi-dev 
</pre>
Some Ubuntu systems also requires OpenGL to be installed manually:
<pre>
sudo apt-get install libglu1-mesa-dev freeglut3-dev mesa-common-dev
</pre>

On CentOS:
<pre>
sudo yum update
sudo yum install cmake git gcc-c++ openmpi openmpi-devel
</pre>

On MacOS, you need to use Homebrew to install the required libraries:
<pre>
$ ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/
install/master/install)" < /dev/null 2> /dev/null
</pre>

then type the following command to install the libraries:
<pre>
brew install gcc open-mpi cmake git
</pre>


### 2. Downloading NUFEB
You can use GIT checkout and update commands to get the NUFEB files once and then stay current. 
To do this, use the clone command to create a local copy of NUFEB Github repository:

<pre>
git clone --recursive https://github.com/nufeb/NUFEB.git
</pre>

Once the command completes, a new directory named "NUFEB" will be created on
your machine which contains the latest NUFEB source code, examples, LAMMPS
and thirdparty libraries.
After initial cloning, as bug fixes and new features are added to NUFEB, you can stay
up-to-date by typing the following GIT commands from within the _/NUFEB/_ directory:

<pre>
git checkout master
git pull
</pre>


### 3. Compiling NUFEB
Use the script file install.sh provided in -/NUFEB/_ directory to compile the
code:

<pre>
./install.sh [--options]
</pre>

The [--options] is the additional settings of the compilation. The table below lists all
available options:

| Option  | Description |
| ------------- | ------------- |
| default  | mpi version, no VTK, no HDF5  |
| --serial | serial version  |
| --enable-vtk  | compile with VTK library  |
| --enable-hdf5 | compile with HDF5 library |
| --static | compile as a static library |
| --shared | compile as a shared library |

Note that in order to compile NUFEB with VTK or HDF5 library, you will need to install the library provided in _/NUFEB/thirdparty/_ directory. Then compile the NUFEB with the
corresponding argument. For example, to compile NUFEB with VTK library:

<pre>
cd thirdparty
./install-vtk
cd ..
./install.sh --enable-vtk
</pre>

When finished, you should have an executable _lmp_mpi_ or _lmp_serial_ in _/NUFEB/lammps/src/_
directory and its path will be automatically added to the system.


### 4. Compiling NUFEB with fluid dynamics solver (SediFOAM)
NUFEB employs and extends CFD-DEM solver SediFOAM for the simulation of fluid dynamics. The current version of SediFoam is supported by SediFOAM 2.3.0, 2.3.x, 2.4.0.
We recommend you refer the website https://openfoamwiki.net/index.php/Installation/Linux/OpenFOAM-2.4.0 for the OpenFoam installation. Then use the script _install-sedifoam.sh_
in _/NUFEB/thirdparty/_ directory to compile the code:

<pre>
cd thirdparty
./install-sedifoam.sh
</pre>