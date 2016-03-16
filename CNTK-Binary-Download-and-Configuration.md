The Computational Network Toolkit (CNTK) supports both Windows and Linux 64bit platforms.

We only build release versions after milestones. We encourage users to enlist the 
source code to get most updated features and bug fixes, and to contribute back to the 
toolkit community.

#### Windows
Compiled with Microsoft Visual Studio 2013, ACML 5.3.1, and gpu versions with CUDA 7.0. 

##### Prerequisites

Ensure that the following prerequisites are installed on your system:
* [Visual C++ Redistributable Package for Visual Studio 2013](https://www.microsoft.com/en-ie/download/details.aspx?id=40784)
* [Visual C++ Redistributable Package for Visual Studio 2012](https://www.microsoft.com/en-us/download/details.aspx?id=30679) 
* [Microsoft MPI](https://msdn.microsoft.com/en-us/library/windows/desktop/bb524831(v=vs.85).aspx) of version 7 or later. Note, that you need **run-time** (file ```MSMpiSetup.exe```) and **not** SDK.
* For GPU systems ensure that you have the [latest NVIDIA driver](http://www.nvidia.com/Download/index.aspx?lang=en-us)

For correct work of ACML library, set the following environment variable:
```
ACML_FMA=0
```
No further perquisites are required, but you may want to get yourself familiar with [Developer setup for CNTK on Windows](./Setup-CNTK-on-Windows)

##### Download

Download the required binary package from [CNTK Releases page](../releases) and extract it to your machine.

You may quickly verify the correctness of installation using [this procedure](./Setup-CNTK-on-Windows#quick-test-of-cntk-build-functionality).

 
### Linux

##### Prerequisites
Today you have to install all required prerequisites manually. We work to make a package, that includes the required dependencies and hope to deliver it soon.

The following needs to be installed:

##### All systems
* [C++ Compiler](./Setup-CNTK-on-Linux#c-compiler)
* [ACML](./Setup-CNTK-on-Linux#acml)
* [Open MPI](./Setup-CNTK-on-Linux#open-mpi)
* If you want to use **CNTK Image Reader**, install [Open CV](./Setup-CNTK-on-Linux#optional-opencv). Note, that if you plan to install **CUDA** (see next section), install Open CV **after** you have installed CUDA

##### GPU Systems
For GPU systems **in addition to the above** you need to install:
* [CUDA 7.0](./Setup-CNTK-on-Linux#cuda-70)

##### Download

Download the required binary package from [CNTK Releases page](../releases) and extract it to your machine.

You may quickly verify the correctness of installation using [this procedure](./Setup-CNTK-on-Linux#quick-test-of-cntk-build-functionality).
