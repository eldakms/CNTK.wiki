##Overview
The CNTK Eval NuGet package is a NuGet package containing the necessary libraries and assemblies to enable .Net and Windows C++ applications to perform CNTK model evaluation. There are 3 Nuget packages 
* CNTK.CPU: it contains [CNTK Library C# Eval API]((./CNTK-Library-Evaluation-Overview), and used for CPU only devices.
* CNTK.GPU: it contains [CNTK Library C# Eval API]((./CNTK-Library-Evaluation-Overview), and used for devices with GPU.
* Microsoft.Research.CNTK.CpuEval-mkl: it contains [CNTK EvalDll API](./EvalDLL-Evaluation-Overview). It supports CPU only.

##Installation
The package may be obtained through the NuGet Package Manager inside Visual Studio by searching for "CNTK", or downloaded directly from NuGet:

[https://www.nuget.org/packages/CNTK.CPU/](https://www.nuget.org/packages/CNTK.CPU/)
[https://www.nuget.org/packages/CNTK.GPU/](https://www.nuget.org/packages/CNTK.GPU/)
[https://www.nuget.org/packages/Microsoft.Research.CNTK.CpuEval-mkl/](https://www.nuget.org/packages/Microsoft.Research.CNTK.CpuEval-mkl/)

The current version is 2.0-beta8. When installing, please select the option "Include Prerelease" in "Manage Nuget Packages".

The CNTK Eval NuGet package may be installed on a Visual C++ or .Net project (C#, VB.Net, F#, ...). Once installed the project will contain a reference to the managed dll and the required dependent binary libraries will be copied to the output directory.

For instructions on how to install a NuGet package, please refer to the NuGet documentation at:

[https://docs.nuget.org/consume/installing-nuget](https://docs.nuget.org/consume/installing-nuget)

##Current Release
The current release of CNTK Eval Nuget Packages support the following interfaces
* [CNTK Library C# Eval Interface](./CNTK-Library-Managed-API)
* [EvalDll C# Interface](./Managed-EvalDLL-API) 
* [EvalDll C++ Interface](./Native-EvalDLL-API)

##Linux
There is a Linux equivalent set of libraries (albeit not available through NuGet) that enables CNTK model evaluations in Linux using C++. Refer to the [Linux Eval Page](./CNTK-Evaluation-Overview#evaluating-a-model-programmatically-in-linux) for details on this library.
