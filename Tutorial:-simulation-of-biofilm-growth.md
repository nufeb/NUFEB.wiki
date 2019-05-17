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

Build vtk library for visualising simulation result:
<pre>
cd NUFEB
cd thirdparty
./install-vtk.sh
</pre>
This installation will take a while (20-60 mins depending on your system) to complete.

Build NUFEB binary with vtk:
<pre>
cd ..
./install-vtk.sh
</pre>

