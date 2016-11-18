##Overview
The CNTK Eval NuGet package is a NuGet package containing the necessary libraries and assemblies to enable .Net and Windows C++ applications to perform CNTK model evaluation. 

##Installation
The package may be obtained through the NuGet Package Manager inside Visual Studio by searching for "CNTK", or downloaded directly from NuGet:

[https://www.nuget.org/packages/Microsoft.Research.CNTK.CpuEval-mkl/](https://www.nuget.org/packages/Microsoft.Research.CNTK.CpuEval-mkl/)

The current version is 2.0-beta3. When installing, please select the option "Include Prerelease" in "Manage Nuget Packages".

The CNTK Eval NuGet package may be installed on a Visual C++ or .Net project (C#, VB.Net, F#, ...). Once installed the project will contain a reference to the EvalWrapper.dll (for .Net), or the Eval.h (for C++) and the required binary libraries will be copied to the output directory.

For instructions on how to install a NuGet package, please refer to the NuGet documentation at:

[https://docs.nuget.org/consume/installing-nuget](https://docs.nuget.org/consume/installing-nuget)

##Current Release
The current release of CNTK Eval Nuget Package supports the following interfaces
* [C# Eval Interface](https://github.com/Microsoft/CNTK/wiki/Managed-Evaluation-Interface) 
* [C++ Eval Interface](https://github.com/Microsoft/CNTK/wiki/Native-Evaluation-Interface)

It does not support CNTK Library API yet. If you want to use CNTK2 Library API to evaluate a model, you can directly use CNTK Library binaries. Please see [samples](https://github.com/Microsoft/CNTK/tree/master/Examples/Evaluation/CPPEvalV2Client) for details. The C# Eval interface supporting CNTK Library API is currently working-in-process and will be available soon.

Please note that currently the CNTK Eval NuGet package supports CPU-Only computations (no GPU) and uses the MKL library.

##Linux
There is a Linux equivalent set of libraries (albeit not available through NuGet) that enables CNTK model evaluations in Linux using C++. Refer to the [Linux Eval Page](https://github.com/Microsoft/CNTK/wiki/CNTK-Evaluation-Overview#evaluating-a-model-programmatically-in-linux) for details on this library.
