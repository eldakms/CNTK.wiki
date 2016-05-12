## Cloning the Source Code
-------------------------------

Before proceeding further, please note, that if you plan modifications to the CNTK code you should read the information on [[Developing and Testing]] in this Wiki.

The CNTK project uses Git as the source version control system. After installing Git for your OS you can clone the CNTK source code with the command

    git clone https://github.com/Microsoft/cntk

If you have Visual Studio 2013 installed, Git is already available. This <a href="http://blogs.msdn.com/b/visualstudioalm/archive/2013/02/06/set-up-connect-and-publish-using-visual-studio-with-git.aspx" target="_blank">blog post</a> about "Microsoft Application Lifestyle Management" gives a good overview about Git support in Visual Studio. Once you have cloned the CNTK repository to your local machine you can use Git from inside Visual Studio for your day-to-day work.

**IMPORTANT!** The procedure above does not provide you the access to the parallel-training methods "1-bit Stochastic Gradient Descent (1bit-SGD)" and "BlockMomentum." If you want to build CNTK with these functionalities enabled, read the instructions on [this page](./Enabling-1bit-SGD) and then proceed with installation.

-------------------------
Below we describe the installation of the required prerequisites. If you would like to know what prerequisite configuration is used in the CNTK production environment, i.e. what we use internally for building and testing, see [this section](./Test-Configurations) 


## Windows Visual Studio Setup (64-bit OS only)
-------------------------------

Install Visual Studio 2013. After installation make sure to
install Update 5 or higher: Go to menu Tools -> Extensions and
Updates -> Updates -> Product Updates -> Visual Studio 2013 Update 5
(or higher if applicable).

### Preparation

If you decide to follow all default dependencies and locations, copy-paste the following instructions into an CMD shell with administrator privileges (i.e. a Windows Command Prompt that you opened with "Run as administrator"). This creates a number of directories you will need to `unzip` files into, and install the necessary environment variables:
```
mkdir c:\src
mkdir c:\local
mkdir c:\AMD
mkdir c:\NVIDIA\cudnn-4.0
setx           CUDA_PATH "C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v7.5
setx      CUDA_PATH_V7_5 "C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v7.5
setx            CUB_PATH c:\src\cub-1.4.1\
setx          CUDNN_PATH C:\NVIDIA\cudnn-4.0\cuda
setx  BOOST_INCLUDE_PATH c:\local\boost_1_59_0
setx      BOOST_LIB_PATH c:\local\boost_1_59_0\lib64-msvc-12.0
setx           ACML_PATH C:\AMD\acml5.3.1\ifort64_mp
setx         OPENCV_PATH C:\src\opencv\build
setx           ZLIB_PATH C:\src\zlib\install
setx ACML_FMA 0
```
### CUDA

Install CUDA 7.5 from the <a href=" https://developer.nvidia.com/cuda-downloads" target="_blank">Nvidia website</a>. During the installation process, select "Custom" installation, and make sure the option "CUDA Visual Studio Integration" is ticked, too.

     https://developer.nvidia.com/cuda-downloads

Make sure the following CUDA environment variables are set to the correct path (the installer will create these for you):

    CUDA_PATH=C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v7.5
    CUDA_PATH_V7_5=C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v7.5

Download NVidia CUB from <a href="https://github.com/NVlabs/cub/archive/1.4.1.zip" target="_blank">GitHub</a> ...

    https://github.com/NVlabs/cub/archive/1.4.1.zip

... and unzip the archive into a directory on your local disk, set the environment variable CUB_PATH to that location (```setx``` may require a Windows Command Prompt started with "Run as administrator"):

    setx CUB_PATH c:\src\cub-1.4.1\

As a sanity check: With these suggested settings, you should have the file `cub.cuh` at `C:\src\cub-1.4.1\cub\cub.cuh`

Install [NVIDIA CUDA Deep Neural Network library (cuDNN)](https://developer.nvidia.com/cuDNN) by downloading the Windows version of cuDNN v4 using the following [link](http://developer.download.nvidia.com/compute/redist/cudnn/v4/cudnn-7.0-win-x64-v4.0-prod.zip). Unzip the file to a folder, e.g. c:\NVIDIA\cudnn-4.0 and set environment variable CUDNN_PATH to the cuDNN cuda directory, for example:

    setx CUDNN_PATH C:\NVIDIA\cudnn-4.0\cuda

As a sanity check: With these suggested settings, you should have the file `cudnn.h` at `C:\NVIDIA\cudnn-4.0\cuda\include\cudnn.h`

### Boost

We are using the Boost library (http://www.boost.org/) for unit tests. We are probably going to incorporate the Boost library into CNTK code in the future. Download and install boost version 1.59 (you need msvc-12.0 binaries) from <a href="http://sourceforge.net/projects/boost/files/boost-binaries/1.59.0/boost_1_59_0-msvc-12.0-64.exe/download" target="_blank">Sourceforge</a>.

Set the environment variable BOOST_INCLUDE PATH to your boost installation, e.g.:

    setx BOOST_INCLUDE_PATH c:\local\boost_1_59_0

Set the environment variable BOOST_LIB_PATH to the boost libraries, e.g.:

    setx c:\local\boost_1_59_0\lib64-msvc-12.0

To integrate Boost into the Visual Studio Test Framework you can install a runner for Boost tests in VS from the <a href="https://visualstudiogallery.msdn.microsoft.com/5f4ae1bd-b769-410e-8238-fb30beda987f" target="_blank">VisualStudio Gallery</a>.

### ACML

Install ACML 5.3.1 or above (make sure to pick the ifort64_mp variant, e.g.,
acml5.3.1-ifort64.exe) from the <a href="http://developer.amd.com/tools/cpu-development/amd-core-math-library-acml/acml-downloads-resources/" target="_blank">AMD website</a>.

Set the environment variable ACML_PATH, to the folder you installed the library to, e.g.

    setx ACML_PATH C:\AMD\acml5.3.1\ifort64_mp

If you are running on an Intel processor with FMA3 support, it may be required
to ```setx ACML_FMA 0``` in your environment to work around a known bug in
this version of the ACML library.

### MKL

An alternative to the ACML library are the <a href="https://software.intel.com/en-us/intel-math-kernel-library-evaluation-options" target="_blank">Intel MKL libraries</a>.

To use MKL you have to specify ```USE_MKL``` in the ```Math``` project by going opening Project Properties and then going to Configuration Properties -> C/C++ -> All Options -> Preprocessor Definitions. MKL is faster and more
reliable on Intel chips, but it might require a license.

### MS-MPI

Install the latest Microsoft MS-MPI SDK (version 7 or later) and runtime from <a href="https://msdn.microsoft.com/en-us/library/bb524831(v=vs.85).aspx" target="_blank">Microsoft Developer Network</a>.

### OPTIONAL. OpenCV

If you want to build the **CNTK Image Reader**, you need to install [Open Source Computer Vision (OpenCV)](http://opencv.org/).

(See also next section if you want Image Reader to support *ZIP file format*)

Download and install [version 3.0 for Windows](http://sourceforge.net/projects/opencvlibrary/files/opencv-win/3.0.0/opencv-3.0.0.exe/download).

Set environment variable OPENCV_PATH to the OpenCV build folder, e.g.

    setx OPENCV_PATH C:\src\opencv\build

### OPTIONAL. zlib and libzip

If you want to build the **CNTK Image Reader**, that supports **ZIP File format**, you need to install [zlib](http://zlib.net/) and [libzip](http://nih.at/libzip/) libraries.

Please note, that you also need to install **OpenCV** to build CNTK Image Reader. See previous section.

*(The process described below is somewhat tedious and cumbersome. We currently are working on providing an easier option of enabling zlib and libzip and will publish it soon)*<sup>[*](#zlibfootnote1)</sup>

We use the following installation paths in our instructions:
* zlib sources: ```c:\zlib```
* libzip sources: ```c:\libzip```
* Build directory for zlib and libzip binaries: ```c:\zip```

You can use any paths you like, but note the remark on target folder for binaries below 

* Install [CMake](https://cmake.org/download/). Include CMake binaries folder to your ```PATH```
* Download [zlib source code](http://zlib.net/) and unpack it to ```c:\zlib```
* Download [libzip source code](http://nih.at/libzip/) and unpack to ```c:\libzip```

**IMPORTANT!** The following two aspects are important:
* Build commands for zlib and libzip should use *the same* target folder for binaries (specified via ```-DCMAKE_INSTALL_PREFIX``` parameter in ```cmake``` command below)
* Build order is important. You should *build zlib first* because libzip is dependent on it.

#### Command prompt environment for build
Use **VS2013 x64 Native Tools Command Prompt** for executing all commands described below. You will find the correspondent shortcut in
```
%ProgramFiles(x86)%\Microsoft Visual Studio 12.0\Common7\Tools\Shortcuts
```

#### Building zlib

Execute the following commands from *VS2013 x64 Native Tools Command Prompt*:
```
cd c:\zlib
mkdir build
cd build
cmake .. -G"Visual Studio 12 2013 Win64" -DCMAKE_INSTALL_PREFIX="C:\zip"
msbuild /P:Configuration=Release INSTALL.vcxproj
```

#### Building libzib

Execute the following commands from *VS2013 x64 Native Tools Command Prompt*:
```
cd c:\libzip
mkdir build
cd build
cmake .. -G"Visual Studio 12 2013 Win64" -DCMAKE_INSTALL_PREFIX="C:\zip"
msbuild libzip.sln /t:zip /P:Configuration=Release
cmake -DBUILD_TYPE=Release -P cmake_install.cmake

```
MSBuild command above may generate some warnings. It is expected and may be ignored.

The last ```cmake``` command from the list above will generate the following error:
```
CMake Error at src/cmake_install.cmake:34 (file):
  file INSTALL cannot find "C:/libzip/build/src/Release/zipcmp.exe".
```
It is expected and may be ignored - all required binaries (```zip.dll``` and ```zlib.dll```) should be already in ```C:\zip\bin```

#### Preparing the environment

* Go to ```C:\zip\bin``` and rename ```zlib.dll``` to ```zlib1.dll``` (see Question 2 in [zlib DLL FAQ](http://www.zlib.net/DLL_FAQ.txt) for details)
* Set the following environment variable:

    setx ZLIB_PATH c:\zip

<a name="zlibfootnote1">*</a>: Build instructions in this section are based on the information from [this post](http://stackoverflow.com/questions/10507893/libzip-with-visual-studio-2010)

### Double-checking the setup

Once done, run these commands to help verify that all has been installed as expected:
```
dir "%CUDA_PATH%"
dir "%CUDA_PATH_V7_5%"
dir %CUB_PATH%
dir %CUDNN_PATH%
dir %BOOST_INCLUDE_PATH%
dir %BOOST_LIB_PATH%
dir %ACML_PATH%
dir %OPENCV_PATH%
dir %ZLIB_PATH%
```

### Building CNTK

Open the CNTK solution and build the CNTK project, making sure to select the build configuration you want (Debug or Release for builds that can take advantage of the GPU).

**IMPORTANT!** There are some limitations in the CNTK build machine configuration. We are working on fixing this, but for the time being please ensure the following:
* System locale on Build Machine is set to English (known [bug](../issues/47))
* Do not use very long paths to CNTK code and build directories. Build procedure using XCOPY that usually has issues with paths over 259 characters
* We found that if you have VS 2013 and VS 2012 or VS 2010 installed simultaneously it may cause build failures. Therefore we recommend to have a "clean" installation of Visual Studio 2013.

### Quick test of CNTK build functionality

To ensure that CNTK is working properly in your system, you can quickly run [Simple2d example](../blob/master/Examples/Other/Simple2d/README.md) from [CNTK Examples set](./Examples). This example trains a simple network and can be directed to use either CPU or GPU, which helps quickly ensure that CNTK is functioning properly.

Below we assume that the CNTK repository is cloned to ```c:\Repos\cntk``` and ```build\x64\release``` was used as a sub-directory for the build.

* Open Command Prompt
* Provide the path to the CNTK binaries (via Environment Variable or for Command Prompt session using the first command below) and switch to the Simple2d directory:
```
set PATH=C:\Repos\cntk\build\x64\release;%PATH%
cd C:\Repos\cntk\Examples\Other\Simple2d\Data
```
First try the example (note UNIX-style slashes in config file path):
```
cntk configFile=../Config/Simple.cntk
``` 
If the sample runs, i.e. if there are no error messages, you will get output related first to reading the configuration, followed by the output of the actual network training. Running the command a second time will report that the model has already been trained. To perform the training again, you must first remove the existing models by using the following command:
```
del ..\Output\Models\*.*
```
#### Trying CNTK with CPU

As seen previously, the Simple2d example produces an extensive output. Among this output is information regarding what processor was used for the Network Builder.
If you perform the following this command:
```
cntk configFile=../Config/Simple.cntk 1> out.txt 2>&1
```
and look for the string ```Builder Using``` in the resulting file ```out.txt```  you should be able to find this line
```
SimpleNetworkBuilder Using CPU
```
It tells us that CNTK was indeed using CPU.

#### Trying CNTK with GPU

If you build CNTK for GPU usage, try using GPU by executing the following command:
```
cntk configFile=../Config/Simple.cntk deviceId=auto 1> out.txt 2>&1
```
Look for the string ```Builder Using``` in the resulting file ```out.txt```. In this case you should see:
```
SimpleNetworkBuilder Using GPU 0
```
Note that GPU id may be different. ```deviceId``` parameter defines what processor to use for Network Builder:
* ```deviceId=-1``` means use CPU. Default value
* ```deviceId=X``` where X is an integer >=0 means use GPU X, i.e. ```deviceId=0``` means GPU 0, etc.
* ```deviceId=auto``` means use GPU, select GPU automatically


### Contributing to CNTK code

If you plan modifications to the code you should read the information on [[Developing and Testing]] in this Wiki.

**Next steps**
* [[Enabling 1bit SGD]]
* [[Developing and Testing]]
* [[CNTK usage overview]]
* [[Examples]]