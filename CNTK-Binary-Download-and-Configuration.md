The Computational Network Toolkit (CNTK) supports both Windows and Linux 64bit platforms.

We only build release versions after milestones. We encourage users to enlist the 
source code to get most updated features and bug fixes, and to contribute back to the 
toolkit community.

#### Windows
Compiled with Microsoft Visual Studio 2013, ACML 5.3.1, and gpu versions with CUDA 7.0. 

##### Prerequisites

Ensure that the following prerequisites are installed on your system:
* [Visual C++ Redistributable Package for Visual Studio 2013](https://www.microsoft.com/en-ie/download/details.aspx?id=40784)
* [Microsoft MPI](https://msdn.microsoft.com/en-us/library/windows/desktop/bb524831(v=vs.85).aspx) of version 7 or later. Note, that you need **run-time** (file ```MSMpiSetup.exe```) and **not** SDK.

For correct work of ACML library, set the following environment variable:
```
ACML_FMA=0
```
No further perquisites are required, but you may want to get yourself familiar with [Developer setup for CNTK on Windows](./Setup-CNTK-on-Windows)

##### Download

Download the required binary package from [CNTK Releases page](../releases) and extract it to your machine.

You may quickly verify the correctness of installation using [this procedure](./Setup-CNTK-on-Windows#quick-test-of-cntk-build-functionality).

 
### Linux

##### For GPU machine
1. Download and unzip from the [release page](../releases)
2. Download and install CUDA for your Linux distro 
https://developer.nvidia.com/cuda-downloads?sid=742762
3. Install the GPU deployment kit from NVIDIA by going to 
https://developer.nvidia.com/gpu-deployment-kit Download the .run file, make it 
executable and run it.
4. Download and install the latest video driver for your CUDA-enabled GPU: 
http://www.nvidia.com/download/driverResults.aspx/84721/en-us
5. Set your cuda path (you can follow: 
http://docs.nvidia.com/cuda/cuda-getting-started-guide-for-linux/#environment-setup ).
6. Install OpenMPI 1.10.0. Install OpenMPI 1.10.0 
from http://www.open-mpi.org/software/ompi/v1.10/ 
7. Set the environment variable ACML_FMA=0

For CPU-only machine

1. Download and unzip CPU only archive
2. Set the environment variable ACML_FMA=0

You are ready to run CNTK (bin/cntk)

### Downloads location

To download the binaries, go to [Releases page](../releases).