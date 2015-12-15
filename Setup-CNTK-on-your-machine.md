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

Install CUDA 7.0 from

    https://developer.nvidia.com/cuda-toolkit-70

and NVidia CUB from

    https://github.com/NVlabs/cub/archive/1.4.1.zip

by unzipping the archive and setting environment variable CUB_PATH to the location, e.g.:

    CUB_PATH=c:\src\cub-1.4.1

The easiest way to set a global environment variable is to press the windows
key, and then in the search interface start typing: edit environment
variables. Then close and reopen CMD shells and Visual Studio.

### Boost

We are using the BOOST library (http://www.boost.org/) for unit tests. We are probably going to incorporate the BOOST library into CNTK code in the future We are currently using BOOST 1.59. Download and install boost version 1.59 (you need msvc-12.0 binaries) from here: http://sourceforge.net/projects/boost/files/boost-binaries/1.59.0/boost_1_59_0-msvc-12.0-64.exe/download 

Set the environment variable BOOST_INCLUDE PATH to your boost installation, e.g.:

    BOOST_INCLUDE_PATH=c:\local\boost_1_59_0

Set the environment variable BOOST_LIB_PATH to the boost libraries, e.g.:

    BOOST_LIB_PATH=c:\local\boost_1_59_0\lib64-msvc-12.0

To integrate BOOST into the Visual Studio test framework you can install a runner for BOOST tests in VS from here: https://visualstudiogallery.msdn.microsoft.com/5f4ae1bd-b769-410e-8238-fb30beda987f 

### ACML

Install ACML 5.3.1 or above (make sure to pick the ifort64_mp variant, e.g.,
acml5.3.1-ifort64.exe) from

    http://developer.amd.com/tools/cpu-development/amd-core-math-library-acml/acml-downloads-resources/

Set the environment variable ACML_PATH, to the folder you installed the library to, e.g.

    ACML_PATH=C:\AMD\acml5.3.1\ifort64_mp

If you are running on an Intel processor with FMA3 support, we also
advise to set ACML_FMA=0 in your environment to work around an issue in
the ACML library.

### MKL

An alternative to the ACML library are the Intel MKL libraries. 

    https://software.intel.com/en-us/intel-math-kernel-library-evaluation-options

To use MKL you have to define USE_MKL in the CNTKMath project. MKL is faster and more
reliable on Intel chips, but it might requires a license.

### MS-MPI

Install the latest Microsoft MS-MPI SDK and runtime from

    https://msdn.microsoft.com/en-us/library/bb524831(v=vs.85).aspx

### OpenCV

If you want to use ImageReader, install OpenCV v3.0.0. Download and
install OpenCV v3.0.0 for Windows from

    http://opencv.org/downloads.html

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

Install needed libraries as indicated in the Windows section above on
your Linux box. You need GCC 4.8.4 or above.

Create a directory to build in and make a Config.make in the
directory that provides:

   * ACML_PATH= path to ACML library installation (only if MATHLIB=acml)

   * MKL_PATH= to MKL library installation (only if MATHLIB=mkl)

   * GDK_PATH= path to cuda gdk installation, such that
$(GDK_PATH)/include/nvidia/gdk/nvml.h exists (defaults to /usr)

   * BUILDTYPE= release (default) or debug

   * MATHLIB= acml (default) or mkl

   * CUDA_PATH= path to CUDA (if not specified, GPU will not be
enabled)

  * CUB_PATH= path to NVidia CUB installation, such that the
file $(CUB_PATH)/cub/cub.cuh exists (defaults to /usr/local/cub-1.4.1)

  * KALDI_PATH= Path to Kaldi (if not specified, Kaldi plugins will
not be built)

  * OPENCV_PATH= path to OpenCV 3.0.0 installation, such that the
directory $(OPENCV_PATH) exists (defaults to /usr/local/opencv-3.0.0)

Build the clean version using the following commands from the cntk folder

    mkdir -p build/release && cd build/release && ../../configure --with-buildtype=release

then

    make -j all

Note: If you make modifications to the code, please first disable the
insertion of TAB characters in your editor.
