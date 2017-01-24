  
  
## Eval samples in CNTK binary download package 
The CNTK binary download package also includes samples for using the eval library in C++, C#/.NET and Python. To download this package please see the [CNTK Releases page](https://github.com/Microsoft/CNTK/releases).

### CNTK Library Eval C++/C# Examples
The [CNTKLibraryEvalExamples](https://github.com/Microsoft/CNTK/blob/master/Examples/Evaluation/CNTKLibraryEvalExamples.sln) contains code samples demonstrating how to use the CNTK Library Eval API in C++ and C#. 
- [`CNTKLibraryCSEvalCPUOnlyExamples`](https://github.com/Microsoft/CNTK/blob/master/Examples/Evaluation/CNTKLibraryCSEvalCPUOnlyExamples) uses the [CNTK Library CPU-Only Nuget package]((https://www.nuget.org/packages/CNTK.CPU/)) to evaluate models on CPU-only devices in C#. 
- [`CNTKLibraryCSEvalGPUExamples`](https://github.com/Microsoft/CNTK/blob/master/Examples/Evaluation/CNTKLibraryCSEvalGPUExamples) uses the [CNTK Library GPU Nuget package]((https://www.nuget.org/packages/CNTK.GPU/)) to evaluate models on GPU devices in C#. 
- [`CNTKLibraryCPPEvalExamples`](https://github.com/Microsoft/CNTK/blob/master/Examples/Evaluation/CNTKLibraryCPPEvalExamples) uses the CNTK Library C++ API to evaluate models on both CPU and GPU devices. 

On Windows, 
- You need Visual Studio 2015 update 3 for using these samples.
- The samples should be built for the 64-bit target platform and with the release configuration. Otherwise some issues arise when calling the library. Please also refer to the [[Troubleshoot CNTK]] page for more information.
- After a successful build, the executable is saved under the $(SolutionDir)..\\..\$(Platform)\$(ProjectName).$(Configuration)\ folder, e.g. ..\\..\X64\CNTKLibraryCSEvalCPUOnlyExamples.Release\CNTKLibraryCSEvalCPUOnlyExamples.exe.
- For C++ examples, the required lib, CNTKLibrary-2.0.lib, should be located in $(SolutionDir)..\\..\cntk for building. In order to run the program, the directory containing CNTKLibrary-2.0.dll and other dependent dlls, usually the $(SolutionDir)..\\..\cntk\, should be included in the search path of dlls for your application, e.g. as a part of the PATH environment variable.
 
On Linux, only C++ is supported. Please refer to Makefile for building samples. The target name CNTKLIBRARY_CPP_EVAL_EXAMPLES is used to build CNTKLibraryCPPEvalExamples. 
 
### EvalDll Eval C++/C# Examples
The [EvalClients.sln](https://github.com/Microsoft/CNTK/blob/master/Examples/Evaluation/EvalClients.sln) contains the following projects demonstrating how to use the CNTK EvalDLL in C++ and C#. 
- [`CPPEvalClient`](https://github.com/Microsoft/CNTK/tree/master/Examples/Evaluation/CPPEvalClient): this sample uses the C++ EvalDLL.
- [`CPPEvalExtendedClient`](https://github.com/Microsoft/CNTK/tree/master/Examples/Evaluation/CPPEvalExtendedClient): this sample uses the C++ extended Eval interface in EvalDLL to evalute a RNN model. 
- [`CSEvalClient`](https://github.com/Microsoft/CNTK/tree/master/Examples/Evaluation/CSEvalClient): this sample uses the C# EvalDLL (only for Windows). It uses the [CNTK EvalDll Nuget Package](https://www.nuget.org/packages/Microsoft.Research.CNTK.CpuEval-mkl/). 
 
On Windows, The solution file [EvalClients.sln](https://github.com/Microsoft/CNTK/blob/master/Examples/Evaluation/EvalClients.sln) is used to build and run samples. Please note 
- You need Visual Studio 2015 update 3 for using these samples.
- The samples should be built for the 64-bit target platform and with the release configuration. Otherwise some issues arise when calling the library. Please also refer to the [[Troubleshoot CNTK]] page for more information.
- After a successful build, the executable is saved under the $(SolutionDir)..\\..\$(Platform)\$(ProjectName).$(Configuration)\ folder, e.g. ..\\..\X64\CPPEvalClient.Release\CppEvalClient.exe. 
- For C++ examples, the required lib, EvalDll.lib, should be located in $(SolutionDir)..\\..\cntk for building. In order to run the program, the directory containing EvalDll.dll and other dependent dlls, usually the $(SolutionDir)..\\..\cntk\, should be included in the search path of dlls for your application, e.g. as a part of the PATH environment variable.
 
On Linux, please refer to Makefile for building samples. The target name EVAL_CLIENT, and EVAL_EXTENDED_CLIENT are used to build these projects. 
 
### Python Eval Examples
You can also use Python to evaluate a pre-trained model as described [here](./Evaluate-a-saved-convolutional-network).
