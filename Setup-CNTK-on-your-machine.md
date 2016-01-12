## Cloning the Source Code (Windows)
-------------------------------

The CNTK project uses Git as the source version control system.

If you have Visual Studio 2013 installed, Git is already
available. This [blog post](http://blogs.msdn.com/b/visualstudioalm/archive/2013/02/06/set-up-connect-and-publish-using-visual-studio-with-git.aspx) about "Microsoft Application Lifestyle Management" gives a good overview about Git support in Visual Studio. You can follow the [Clone a remote Git repository to your dev machine] (http://blogs.msdn.com/b/visualstudioalm/archive/2013/02/06/set-up-connect-and-publish-using-visual-studio-with-git.aspx#clone) and connect to "https://git01.codeplex.com/cntk" to clone the source code.

Otherwise you can install Git for your OS from the Using Git with CodePlex page and clone the CNTK source code with the command

    git clone https://git01.codeplex.com/cntk


## Cloning the Source Code (Linux/Mac)
-------------------------------

Linux users should clone from this URL: https://git.codeplex.com/cntk

    git clone https://git.codeplex.com/cntk



## Windows Visual Studio Setup (64-bit OS only)
-------------------------------

Install Visual Studio 2013. After installation make sure to
install Update 5 or higher: Go to menu Tools -> Extensions and
Updates -> Updates -> Product Updates -> Visual Studio 2013 Update 5
(or higher if applicable)

### CUDA

Install CUDA 7.0 from the <a href="https://developer.nvidia.com/cuda-toolkit-70" target="_blank">Nvidia website</a>.

and NVidia CUB from <a href="https://github.com/NVlabs/cub/archive/1.4.1.zip" target="_blank">GitHub</a> 
by unzipping the archive and setting environment variable CUB_PATH to the location, e.g.:

    CUB_PATH=c:\src\cub-1.4.1

Install cuDNN to enable fast convolutional networks (this is optional): 
Download Windows version of cuDNN v4 from the <a href="https://developer.nvidia.com/cudnn" target="_blank">NVIDIA website</a> (the site requires registration which is free). Unzip the file to a folder, e.g. c:\NVIDIA\cudnn-4.0. Set environment variable CUDNN_PATH to the cuDNN cuda directory, for example:

    CUDNN_PATH=C:\NVIDIA\cudnn-4.0\cuda 

Restart Visual Studio and rebuild the CNTK solution. 


### Boost

We are using the BOOST library (http://www.boost.org/) for unit tests. We are probably going to incorporate the BOOST library into CNTK code in the future We are currently using BOOST 1.59. Download and install boost version 1.59 (you need msvc-12.0 binaries) from <a href="http://sourceforge.net/projects/boost/files/boost-binaries/1.59.0/boost_1_59_0-msvc-12.0-64.exe/download" target="_blank">Sourceforge</a>.

Set the environment variable BOOST_INCLUDE PATH to your boost installation, e.g.:

    BOOST_INCLUDE_PATH=c:\local\boost_1_59_0

Set the environment variable BOOST_LIB_PATH to the boost libraries, e.g.:

    BOOST_LIB_PATH=c:\local\boost_1_59_0\lib64-msvc-12.0

To integrate BOOST into the Visual Studio test framework you can install a runner for BOOST tests in VS from the <a href="https://visualstudiogallery.msdn.microsoft.com/5f4ae1bd-b769-410e-8238-fb30beda987f" target="_blank">VisualStudio Gallery</a>.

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

Install the latest Microsoft MS-MPI SDK and runtime from <a href="https://msdn.microsoft.com/en-us/library/bb524831(v=vs.85).aspx" target="_blank">Microsoft Developer Network</a>.

### OpenCV

If you want to use ImageReader, install OpenCV v3.0.0. Download and
install OpenCV v3.0.0 for Windows from <a href="http://opencv.org/downloads.html" target="_blank">OpenCV-Org</a>.

Set environment variable OPENCV_PATH to the OpenCV build folder, e.g.

    C:\src\opencv\build

Make sure the following CUDA environment variables are set to the correct path

    CUDA_PATH=C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v7.0
    CUDA_PATH_V7_0=C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v7.0

Open the CNTKSolution and build the CNTK project.

Note: If you make modifications to the code, please first disable the
insertion of TAB characters. If you use Visual Studio as your editor,
goto Tools|Options|Text Editor|C/C++|Tabs and make sure it is set to
Smart Indenting Tab, Indent Size set to 4, and "Insert Spaces" option
selected. You can also load the CppCntk.vssettings file (in the CNTK
home directory) which contains settings for C++ editor. To
import/export the settings, use Tools -> Import and Export
Settings... Visual Studio menu option.

Please do *not* auto-format existing code (Edit -> Advanced ->
Format Document/Ctrl+E,D).


## Linux GCC Setup
-------------------------------
* Get the ACML Math library from http://developer.amd.com/tools-and-sdks/cpu-development/amd-core-math-library-acml/acml-downloads-resources/. Choose the acml-5-3-1-ifort-64bit.tgz option. Untar: ```tar -xzvf ./acml-5-3-1-ifort-64bit.``` Install: ```sudo ./install-acml-5-3-1-ifort-64bit``` 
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
