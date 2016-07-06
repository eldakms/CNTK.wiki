##Overview
The CNTK Eval NuGet package is a NuGet package containing the necessary libraries and assemblies to enable .Net and Windows C++ applications to perform CNTK model evaluation. 

##Installation
The package may be obtained through the NuGet Package Manager inside Visual Studio by searching for "CNTK", or downloaded directly from NuGet:

TODO not there yet:
[https://www.nuget.org/packages/Microsoft.Research.CNTK.CpuEval-mkl/](https://www.nuget.org/packages/Microsoft.Research.CNTK.CpuEval-mkl/)

The CNTK Eval NuGet package may be installed on a Visual C++ or .Net project (C#, VB.Net, F#, ...). Once installed the project will contain a reference to the EvalWrapper.dll (for .Net), or the Eval.h (for C++) and the required binary libraries will be copied to the output directory.

For instructions on how to install a NuGet package, please refer to the NuGet documentation at:

[https://docs.nuget.org/consume/installing-nuget](https://docs.nuget.org/consume/installing-nuget)

##Current Release
Currently the CNTK Eval NuGet package supports CPU-Only computations (no GPU) and uses the ACML library.
In the near future, the corresponding MKL version of this NuGet package will be released.

##Notes
There is a Linux library in development that enables CNTK model evaluations in Linux using C++. Keep referring periodically to the [What's new](./News) page for information on when it will be released.
