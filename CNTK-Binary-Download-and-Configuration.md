The Computational Network Toolkit (CNTK) supports both Windows and Linux 64bit platforms.

We only build release versions after milestones. We encourage users to enlist the 
source code to get most updated features and bug fixes, and to contribute back to the 
toolkit community.

#### Windows

##### Download

Download the required binary package from [CNTK Releases page](../releases) and extract it to your machine.

You will find installation instructions in the ```Install-Windows.txt``` file in the root folder of the archive.

For your convenience the same instructions are presented below at this page.

##### Prerequisites

Ensure that the following prerequisites are installed on your system (you will find all required distribution packages, except for NVIDIA drivers in the ```prerequisites``` folder of the archive; you may also use the links below):
* [Visual C++ Redistributable Package for Visual Studio 2013](https://www.microsoft.com/en-ie/download/details.aspx?id=40784)
* [Visual C++ Redistributable Package for Visual Studio 2012](https://www.microsoft.com/en-us/download/details.aspx?id=30679) 
* [Microsoft MPI](https://msdn.microsoft.com/en-us/library/windows/desktop/bb524831(v=vs.85).aspx) of version 7 or later. Note, that you need **run-time** (file ```MSMpiSetup.exe```) and **not** SDK.
* For GPU systems ensure that you have the [latest NVIDIA driver](http://www.nvidia.com/drivers)

For correct work of ACML library, set the following environment variable:
```
ACML_FMA=0
```
No further prerequisites are required, but you may want to get yourself familiar with [Developer setup for CNTK on Windows](./Setup-CNTK-on-Windows)


To quickly verify the correctness of installation use [this procedure](./Setup-CNTK-on-Windows#quick-test-of-cntk-build-functionality).

---------------
 
### Linux

##### Download

Download the required binary package from [CNTK Releases page](../releases) and extract it to your machine.

You will find installation instructions in the ```Install-Linux.txt``` file in the root folder of the archive.

For your convenience the same instructions are presented below at this page.

##### Prerequisites

You need to install the following prerequisites:

* [C++ Compiler](./Setup-CNTK-on-Linux#c-compiler)
* [Open MPI](./Setup-CNTK-on-Linux#open-mpi)
**IMPORTANT!** We strongly recommend to follow Open MPI installation procedure described by the link above to ensure the correct work of CNTK.
* For GPU systems ensure that you have the [latest NVIDIA driver](http://www.nvidia.com/drivers)

##### Installation

After extracting the archive and installing prerequisites set the following environment variables (we assume that the CNTK archive is extracted to ```/home/username/cntk```):

```
export PATH=/home/username/cntk/cntk/bin:$PATH
export LD_LIBRARY_PATH=/home/username/cntk/cntk/lib:/home/username/cntk/cntk/dependencies/lib:$LD_LIBRARY_PATH
export ACML_FMA=0
```
(```ACML_FMA``` is set to ensure the correct work of ACML library)


To quickly verify the correctness of installation use [this procedure](./Setup-CNTK-on-Linux#quick-test-of-cntk-build-functionality).