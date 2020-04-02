NUFEB does not support direct Windows installation. However, there are a few ways to use NUFEB
on Windows via compatibility layer or virtual machine. If you are using Windows 10 (64bit) -
consider using Windows Subsystem for Linux (WSL). Alternatively, you can use a virtual machine
software and compile and run NUFEB in a Linux virtual machine. 

This page provides instruction for using NUFEB via WSL.

### 1. Install Windows Subsystem for Linux
Follow the steps below to install WSL on Windows 10:
1. Open **Setting**.
2. Click on **Apps**.
3. Under the "Related settings" section, click the **Programs and Features** option.
<img src="https://user-images.githubusercontent.com/3300735/78185685-5aab9500-7463-11ea-845f-370dbe668708.png"
width="600">
4. Click the **Turn Windows features on or off** option from the left pane.

<img src="https://user-images.githubusercontent.com/3300735/78186141-1e2c6900-7464-11ea-8208-f6cce7bf1974.png"
width="800">

5. This opens a dialog with a list of features you can install. Check the **Windows Subsystem for Linux** option and press **OK**.

<img src="https://user-images.githubusercontent.com/3300735/78186680-099ca080-7465-11ea-9ded-ce8ba0314f9b.png" 
width="400">

6. Click the **Restart now** button.

### 2. Installing Linux distros from Microsoft Store
1. Open **Microsoft Store**.
2. Search for the Linux distribution that you want to install (for using NUFEB, we recommend Ubuntu 18.04 LTS).

<img src="https://user-images.githubusercontent.com/3300735/78188537-5170f700-7468-11ea-830c-73c08c3058cf.png" 
width="600">

3. Click the **Get** (or **Install**) button.
4. Launch Ubuntu in **Start** menu (e.g, Ubuntu 18.04 LTS).
5. In the bash, create a username and password. 
6. The home directory of WSL is located in <br />
   %LOCALAPPDATA%\Packages\CanonicalGroupLimited.Ubuntu18.04onWindows_79rhkp1fndgsc\LocalState\rootfs (for Ubuntu 18.04 LTS). <br />
   You can Pin this path to the Quick access.

<img src="https://user-images.githubusercontent.com/3300735/78189639-5171f680-746a-11ea-9193-d6535baa0a40.png"
width="700">

### 3. Installing NUFEB
You can now launch Ubuntu bash, and follow [Installing NUFEB on Linux and Mac](https://github.com/nufeb/NUFEB/wiki/Installing-NUFEB-on-Linux-and-Mac) to install the tool (Linux part).

<img src="https://user-images.githubusercontent.com/3300735/78190591-37391800-746c-11ea-87c9-3425b0570616.png"
width="700">


