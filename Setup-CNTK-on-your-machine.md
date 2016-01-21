## Cloning the Source Code (Windows)
-------------------------------

The CNTK project uses Git as the source version control system. After installing Git for your OS you can clone the CNTK source code with the command

    git clone -recursive https://github.com/Microsoft/CNTK

If you have Visual Studio 2013 installed, Git is already available. This [blog post](http://blogs.msdn.com/b/visualstudioalm/archive/2013/02/06/set-up-connect-and-publish-using-visual-studio-with-git.aspx) about "Microsoft Application Lifestyle Management" gives a good overview about Git support in Visual Studio. Once you have cloned the CNTK repository to your local machine you can use Git from inside Visual Studio for your day-to-day work.

## Windows Visual Studio Setup (64-bit OS only)
-------------------------------

Install Visual Studio 2013. After installation make sure to
install Update 5 or higher: Go to menu Tools -> Extensions and
Updates -> Updates -> Product Updates -> Visual Studio 2013 Update 5
(or higher if applicable)

### CUDA

Install CUDA 7.0 from the <a href="https://developer.nvidia.com/cuda-toolkit-70" target="_blank">Nvidia website</a>.

    https://developer.nvidia.com/cuda-toolkit-70

Download NVidia CUB from <a href="https://github.com/NVlabs/cub/archive/1.4.1.zip" target="_blank">GitHub</a> ...

    https://github.com/NVlabs/cub/archive/1.4.1.zip

... and unzip the archive into a directory on your local disk, set the environment variable CUB_PATH to that location:

    CUB_PATH=c:\src\cub-1.4.1

Install cuDNN by downloading the Windows version of cuDNN v4 from the <a href="https://developer.nvidia.com/cudnn" target="_blank">NVIDIA website</a> (the site requires a free registration). Unzip the file to a folder, e.g. c:\NVIDIA\cudnn-4.0 and set environment variable CUDNN_PATH to the cuDNN cuda directory, for example:

    CUDNN_PATH=C:\NVIDIA\cudnn-4.0\cuda

### Boost

We are using the BOOST library (http://www.boost.org/) for unit tests. We are probably going to incorporate the BOOST library into CNTK code in the future. Download and install boost version 1.59 (you need msvc-12.0 binaries) from <a href="http://sourceforge.net/projects/boost/files/boost-binaries/1.59.0/boost_1_59_0-msvc-12.0-64.exe/download" target="_blank">Sourceforge</a>.

Set the environment variable BOOST_INCLUDE PATH to your boost installation, e.g.:

    BOOST_INCLUDE_PATH=c:\local\boost_1_59_0

Set the environment variable BOOST_LIB_PATH to the boost libraries, e.g.:

    BOOST_LIB_PATH=c:\local\boost_1_59_0\lib64-msvc-12.0

To integrate BOOST into the Visual Studio Test Framework you can install a runner for BOOST tests in VS from the <a href="https://visualstudiogallery.msdn.microsoft.com/5f4ae1bd-b769-410e-8238-fb30beda987f" target="_blank">VisualStudio Gallery</a>.

### ACML

Install ACML 5.3.1 or above (make sure to pick the ifort64_mp variant, e.g.,
acml5.3.1-ifort64.exe) from the <a href="http://developer.amd.com/tools/cpu-development/amd-core-math-library-acml/acml-downloads-resources/" target="_blank">AMD website</a>.

Set the environment variable ACML_PATH, to the folder you installed the library to, e.g.

    ACML_PATH=C:\AMD\acml5.3.1\ifort64_mp

If you are running on an Intel processor with FMA3 support, we also
advise to set ACML_FMA=0 in your environment to work around an issue in
the ACML library.

### MKL

An alternative to the ACML library are the <a href="https://software.intel.com/en-us/intel-math-kernel-library-evaluation-options" target="_blank">Intel MKL libraries</a>.

To use MKL you have to define USE_MKL in the CNTKMath project. MKL is faster and more
reliable on Intel chips, but it might requires a license.

### MS-MPI

Install the latest Microsoft MS-MPI SDK (version 7 or later) and runtime from <a href="https://msdn.microsoft.com/en-us/library/bb524831(v=vs.85).aspx" target="_blank">Microsoft Developer Network</a>.

### OpenCV

If you want to use ImageReader, install OpenCV v3.0.0. Download and
install OpenCV v3.0.0 for Windows from <a href="http://opencv.org/downloads.html" target="_blank">OpenCV-Org</a>.

Set environment variable OPENCV_PATH to the OpenCV build folder, e.g.

    C:\src\opencv\build

Make sure the following CUDA environment variables are set to the correct path

    CUDA_PATH=C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v7.0
    CUDA_PATH_V7_0=C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v7.0

Open the CNTKSolution and build the CNTK project.

If you plan modifications to the code you should read the information on [[Developing and Testing]] in this Wiki.

## Linux Setup

### 64-bit OS
You need 64-bit Linux installation to use CNTK.

### C++ Compiler
Ensure your installation has a C++ compiler. Many distributions do not include it by default. Refer to your platform documentation on how to check and obtain C++ compiler.

Example: for Ubuntu run the following command:
```
dpkg --list | grep compiler
```
if in the output you do not see something like
 ```g++-4.8 4.8.4-2ubuntu1~14.04 amd64 GNU C++ compiler```
then C++ compiler is not installed. Install it with
```
sudo apt-get install g++
```

### Git

Install Git on your system as described [here](https://git-scm.com/download/linux)

### ACML

Install AMD Core Math Library (ACML):
* Get the file ```acml-5-3-1-ifort-64bit.tgz``` from   http://developer.amd.com/tools-and-sdks/archive/amd-core-math-library-acml/acml-downloads-resources/
* Install ACML with the following commands:
```
tar -xzvf ./acml-5-3-1-ifort-64bit.tgz
sudo ./install-acml-5-3-1-ifort-64bit.sh
```
accept default installation path
* Add the following environment variable to your current session and your ```.bashrc``` profile:
```
export ACML_FMA=0
export LD_LIBRARY_PATH=/opt/acml5.3.1/ifort64/lib:$LD_LIBRARY_PATH
```

### Open MPI

Install [Open Message Passing Interface Library (Open MPI)](http://www.open-mpi.org/):
* Get installation sources:
```
wget http://www.open-mpi.org/software/ompi/v1.10/downloads/openmpi-1.10.1.tar.gz 
```
* Unpack, build and install Open MPI to ```$HOME/mpi```:
```
tar -xzvf ./openmpi-1.10.1.tar.gz
cd openmpi-1.10.1
./configure --prefix=$HOME/mpi
make -j all
make install
```
* Add the following environment variable to your current session and your ```.bashrc``` profile:
```
export PATH=$HOME/mpi/bin:$PATH
```
----------
### GPU Specific Packages
This section outlines the packages you need to setup to use GPU with CNTK.

If you do NOT intent to use GPU with CNTK and will rely on CPU only, you may skip directly to the [next general section](./Setup-CNTK-on-your-machine#optional-opencv). Otherwise proceed further.

#### Checking your GPU compatibility and getting the latest driver
You need a [CUDA](https://developer.nvidia.com/cuda-zone)-compatible graphic card available to use CNTK GPU capabilities. You can check whether your card is CUDA-compatible [here](https://developer.nvidia.com/cuda-gpus) and [here (for older cards)](https://developer.nvidia.com/cuda-legacy-gpus).

If you have the required card, install the latest driver:
* Select your card and download the driver pack from [here](http://www.nvidia.com/Download/index.aspx?lang=en-us) (usually available as ```.run``` file)
* If your X Windows manager is running driver installation will likely fail. Open remote terminal session to your machine and stop X Windows manager. Refer to your platform documentation for exact commands.

Example: for Ubuntu use the following command:
```
sudo stop lightdm
```

* Install the driver like in the example below (note, that file name may be different for your system):
```
sudo chmod +x ./NVIDIA-Linux-x86_64-352.63.run
./NVIDIA-Linux-x86_64-352.63.run
```
We suggest accepting default installation options

* If stopped during the steps above, start X Windows manager. Refer to your platform documentation for exact commands.

Example: for Ubuntu use the following command:
```
sudo start lightdm
```

#### CUDA 7.0

Download and install NVIDIA CUDA 7.0 Toolkit:
* Find the ```.run``` file for your platform [here](https://developer.nvidia.com/cuda-toolkit-70) and download it either with the browser or copy the link to the required file and use ```wget`` command like in example below (note that the file name may be different for your system):
```
wget http://developer.download.nvidia.com/compute/cuda/7_0/Prod/local_installers/cuda_7.0.28_linux.run
```
* If your X Windows manager is running installation will likely fail. Open remote terminal session to your machine and stop X Windows manager. Refer to your platform documentation for exact commands.

Example: for Ubuntu use the following command:
```
sudo stop lightdm
```
* Install CUDA 7.0 Toolkit (note that the ```.run``` file name may be different for your system):
```
sudo chmod +x ./cuda_7.0.28_linux.run
sudo ./cuda_7.0.28_linux.run
```
**IMPORTANT!** When being asked by the installer:
```
Install NVIDIA Accelerated Graphics Driver for Linux-x86_64 346.46? ((y)es/(n)o/(q)uit):
```
select ```no``` if you have already installed the latest driver by performing the steps in the [previous section](./Setup-CNTK-on-your-machine#checking-your-gpu-compatibility-and-getting-the-latest-driver). If you have not done it, select ```yes```, but we **strongly recommend** to update to the latest driver after installing CUDA toolkit.

If you declined driver installation from CUDA 7.0 package as described in the previous package, you will get the following warning at the end of the installation:
```
***WARNING: Incomplete installation! This installation did not install the CUDA Driver. A driver of version at least 346.00 is required for CUDA 7.0 functionality to work.
To install the driver using this installer, run the following command, replacing <CudaInstaller> with the name of this run file:
    sudo <CudaInstaller>.run -silent -driver
```
Ignore it

* If stopped during the steps above, start X Windows manager. Refer to your platform documentation for exact commands.

Example: for Ubuntu use the following command:
```
sudo start lightdm
```
* Add the following environment variable to your current session and your ```.bashrc``` profile (if you modified default paths during CUDA installation, change the values below accordingly):
```
export PATH=/usr/local/cuda-7.0/bin:$PATH
export LD_LIBRARY_PATH=/usr/local/cuda-7.0/lib64:$LD_LIBRARY_PATH
```
Next step is optional. You may skip further to the [next section](./Setup-CNTK-on-your-machine#gpu-deployment-kit).

##### OPTIONAL. Verifying CUDA 7.0 installation

You may verify your CUDA installation by compiling CUDA samples (we assume default paths were used during CUDA installation). Note that building all samples is a lengthy operation:
```
cd ~/NVIDIA_CUDA-7.0_Samples/
make
```

After the successful build invoke ```deviceQuery``` utility:
```
~/NVIDIA_CUDA-7.0_Samples/1_Utilities/deviceQuery/deviceQuery
```

If everything works well, you should get the output similar to below:
```
/home/alexey/NVIDIA_CUDA-7.0_Samples/1_Utilities/deviceQuery/deviceQuery Starting...

 CUDA Device Query (Runtime API) version (CUDART static linking)

Detected 1 CUDA Capable device(s)

Device 0: "Quadro 600"
  CUDA Driver Version / Runtime Version          7.5 / 7.0
  CUDA Capability Major/Minor version number:    2.1
  Total amount of global memory:                 1016 MBytes (1065734144 bytes)
  ( 2) Multiprocessors, ( 48) CUDA Cores/MP:     96 CUDA Cores
  GPU Max Clock rate:                            1280 MHz (1.28 GHz)
  Memory Clock rate:                             800 Mhz
  Memory Bus Width:                              128-bit
  L2 Cache Size:                                 131072 bytes
  Maximum Texture Dimension Size (x,y,z)         1D=(65536), 2D=(65536, 65535), 3D=(2048, 2048, 2048)
  Maximum Layered 1D Texture Size, (num) layers  1D=(16384), 2048 layers
  Maximum Layered 2D Texture Size, (num) layers  2D=(16384, 16384), 2048 layers
  Total amount of constant memory:               65536 bytes
  Total amount of shared memory per block:       49152 bytes
  Total number of registers available per block: 32768
  Warp size:                                     32
  Maximum number of threads per multiprocessor:  1536
  Maximum number of threads per block:           1024
  Max dimension size of a thread block (x,y,z): (1024, 1024, 64)
  Max dimension size of a grid size    (x,y,z): (65535, 65535, 65535)
  Maximum memory pitch:                          2147483647 bytes
  Texture alignment:                             512 bytes
  Concurrent copy and kernel execution:          Yes with 1 copy engine(s)
  Run time limit on kernels:                     Yes
  Integrated GPU sharing Host Memory:            No
  Support host page-locked memory mapping:       Yes
  Alignment requirement for Surfaces:            Yes
  Device has ECC support:                        Disabled
  Device supports Unified Addressing (UVA):      Yes
  Device PCI Domain ID / Bus ID / location ID:   0 / 2 / 0
  Compute Mode:
     < Default (multiple host threads can use ::cudaSetDevice() with device simultaneously) >

deviceQuery, CUDA Driver = CUDART, CUDA Driver Version = 7.5, CUDA Runtime Version = 7.0, NumDevs = 1, Device0 = Quadro 600
Result = PASS
```
#### GPU Deployment kit

Get and install the latest version of NVIDIA GDU Deployment kit:
* Find the ```.run``` file for your platform [here](https://developer.nvidia.com/gpu-deployment-kit). Select the latest version. Download the file either with the browser or copy the link to the required file and use ```wget`` command like in example below (note that the file name may be different for your system):
```
wget http://developer.download.nvidia.com/compute/cuda/7.5/Prod/gdk/gdk_linux_amd64_352_55_release.run
```
* If your X Windows manager is running installation will likely fail. Open remote terminal session to your machine and stop X Windows manager. Refer to your platform documentation for exact commands.

Example: for Ubuntu use the following command:
```
sudo stop lightdm
```
* Install GPU Deployment kit (note that the ```.run``` file name may be different for your system):
```
sudo chmod +x ./gdk_linux_amd64_352_55_release.run
sudo ./gdk_linux_amd64_352_55_release.run
```
We recommend accepting default values during installation.

* If stopped during the steps above, start X Windows manager. Refer to your platform documentation for exact commands.

Example: for Ubuntu use the following command:
```
sudo start lightdm
```

#### CUB

Get and install [NVIDIA CUB](https://github.com/NVlabs/cub).

**IMPORTANT!** Install exactly the NVIDIA CUB version specified below to the specified path because it is being expected by CNTK build configuration program.

Use the following commands:
```
wget https://github.com/NVlabs/cub/archive/1.4.1.zip
unzip ./1.4.1.zip
sudo cp -r cub-1.4.1 /usr/local
```

Next step is optional. You may skip further to the [next section](./Setup-CNTK-on-your-machine#optional-opencv).

#### OPTIONAL. cuDNN

If you would like to use CNTK together with the [NVIDIA CUDA Deep Neural Network library (cuDNN)](https://developer.nvidia.com/cuDNN) get and install cuDNN library during this step.

**IMPORTANT!** Install exactly the cuDNN version specified below to the specified path because it is being expected by CNTK build configuration program.

* Use the following commands:
```
wget http://developer.download.nvidia.com/compute/redist/cudnn/v4/cudnn-7.0-linux-x64-v4.0-rc.tgz
tar -xzvf ./cudnn-7.0-linux-x64-v4.0-rc.tgz
sudo mkdir /usr/local/cudnn-4.0
sudo cp -r cuda /usr/local/cudnn-4.0
```

* Add the following environment variable to your current session and your ```.bashrc``` profile:
```
export LD_LIBRARY_PATH=/usr/local/cudnn-4.0/cuda/lib64:$LD_LIBRARY_PATH
```
----------

This completes GPU Specific section

----------

### OPTIONAL. OpenCV

If you want to build **CNTK Image Reader**, you need to install [Open Source Computer Vision (OpenCV)](http://opencv.org/).

Some aspects to consider:
* OpenCV requires at least 5.5 GB of free disk space
* Building OpenCV is a lengthy process and can take a couple of hours
* If you plan to use both CUDA and OpenCV, [install CUDA first](./Setup-CNTK-on-your-machine#cuda-70)

OpenCV can have many interfaces and options. In this section we cover only parts necessary to build CNTK. Read more about OpenCV installation [here](http://docs.opencv.org/2.4/doc/tutorials/introduction/linux_install/linux_install.html#linux-installation) and more generally [here](http://docs.opencv.org/2.4/doc/tutorials/introduction/table_of_content_introduction/table_of_content_introduction.html).

**IMPORTANT!** Install exactly the OpenCV version specified below to the specified path because it is being expected by CNTK build configuration program.

* Install OpenCV prerequisites. See [OpenCV installation instructions](http://docs.opencv.org/2.4/doc/tutorials/introduction/linux_install/linux_install.html#linux-installation) for the full package list and explanations. See your platform documentation on how to install the packages. 

Example: for Ubuntu use the following command:
```
sudo apt-get install cmake libgtk2.0-dev pkg-config libavcodec-dev libavformat-dev libswscale-dev
```
* Get OpenCV and install it. Use the following commands:
```
wget https://github.com/Itseez/opencv/archive/3.0.0.zip
unzip 3.0.0.zip
cd opencv-3.0.0
mkdir release
cd release
cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/usr/local/opencv-3.0.0 ..
make all
sudo make install
```
Note that in the instructions above we suggest using "plain" ```make``` rather than ```make -j```. We found that using ```make -j``` with OpenCV results in unstable system behavior and may result in build failure and system crash.


### Getting CNTK Source code

Use [Git](./Setup-CNTK-on-your-machine#cuda-70) to clone CNTK Repository and access the source code:
```
git clone https://github.com/Microsoft/CNTK
```
**IMPORTANT!** The command above does not provide you the access to 1-bit Stochastic Gradient Descent (1bit-SGD) component. If you want to build CNTK with 1bit-SGD functionality enabled, read the instructions on [this page](./Enabling-1bit-SGD) and then proceed with installation.

### Building CNTK

To build CNTK use the following commands (we assume that CNTK repository was cloned to ```~/Repos/cntk```):
```
cd ~/Repos/cntk
mkdir build/release
cd build/release
../../configure
```
Ensure that the ```configure``` output corresponds to the packages you installed in the previous sections. I.e. ensure that ```configure``` finds CUDA if installed, etc.
```
make -j all
```
This should produce a release build of CNTK. In case you would like to get a debug build use the following parameter when invoking ```configure```:
```
../../configure --with-buildtype=debug
```

### Quick test of CNTK build functionality

To ensure CNTK correctly works with your system you can quickly run [Simple2d example](../Examples/Other/Simple2d/README.md) from [CNTK Examples set](./Examples). It trains a simple network and can be directed to use CPU or GPU, which helps quickly ensure CNTK correct functioning.

Below we assume that CNTK repository is cloned to ```~/Repos/cntk``` and ```build/release``` was used as a sub-directory for the build.

* Provide path for CNTK binaries and cd to Simple2d directory:
```
export $PATH=$HOME:/Repos/cntk/build/release/bin:$PATH
cd ~/Repos/cntk/Examples/Other/Simple2d/Data
```

* 
* Get the ACML Math library from http://developer.amd.com/tools-and-sdks/cpu-development/amd-core-math-library-acml/acml-downloads-resources/. Choose the acml-5-3-1-ifort-64bit.tgz option. Untar: ```tar -xzvf ./acml-5-3-1-ifort-64bit.tgz``` Install: ```sudo ./install-acml-5-3-1-ifort-64bit.sh``` 
* Set the environment variable ```ACML_FMA=0``` 
* Install the GPU deployment kit from NVIDIA by going to https://developer.nvidia.com/gpu-deployment-kit. Download the ```.run``` file, make it executable and run it. 
* Download and install the latest video driver for your CUDA-enabled GPU: http://www.nvidia.com/download/driverResults.aspx/84721/en-us 
* Install cuDNN to enable fast convolutional networks (this is optional):
  * Download Linux version of cuDNN v4 from NVIDIA website: http://developer.download.nvidia.com/compute/redist/cudnn/v4/cudnn-7.0-linux-x64-v4.0-rc.tgz
  * Unpack the archive to a folder. We recommend using the following folder by default: ```/usr/local/cudnn-4.0```. Make sure the folder structure is preserved when unpacking the archive. 
  * Run ```./configure``` script in CNTK source directory. Verify that cuDNN path was set correctly by the script by looking at Config.make file which should have ```CUDNN_PATH``` set to a proper directory. The script will look for ```/usr/local/cudnn-4.0``` by default. If you installed cuDNN to a different directory then run the script with --with-cudnn option: ```./configure --with-cudnn=<path_to_cudnn4>``` 


 * Permanently (like in .bashrc) do: ```export PATH=/usr/local/cuda-7.0/bin:$PATH``` and: ```export LD_LIBRARY_PATH=/usr/local/cuda-7.0/lib64:/opt/acml5.3.1/ifort64_mp/lib:/usr/local/cudnn-4.0:$LD_LIBRARY_PATH``` 
 * Build CUDA tools: ```cd ~/NVIDIA_CUDA-7.0_Samples/``` and: ```make```. cd into the cntk directory created by your git clone command. 
Configure your cntk build with ```./configure```. If using cuDNN, verify that cuDNN path was set correctly by the script by looking at ```Config.make``` file which should have CUDNN_PATH set to a proper directory. The script will look for /usr/local/cudnn-4.0 by default. If you installed cuDNN to a different directory then run the script with --with-cudnn option: ```./configure --with-cudnn=<path_to_cudnn4>``` 

Build with the make command 

You can build and run simple demo with the Script/build-and-test command. Note: If you make modifications to the code, please first disable the
insertion of TAB characters in your editor.

**Next steps**
* [[Enabling 1bit SGD]]
* [[CNTK usage overview]]
* [[Examples]]