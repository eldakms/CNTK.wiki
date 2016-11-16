This page presents an overview of model evaluation using CNTK.

##CNTK model evaluation methods
Aside from training a model, CNTK also provides two different ways of evaluating the model. The first method is using the CNTK executable itself (similar to the training process), but instead of using the "train" command, the "eval" command is placed in the configuration file. The alternate method for evaluating a CNTK model is to use the evaluation library. Currently both Eval V1 and Eval V2(Beta) library are supported by CNTK. The Eval library is available in C++, python, and C# library on Windows and Linux (C# only for Eval V1, and on Windows). The CNTK source repository has several [C++/C# examples](https://github.com/Microsoft/CNTK/blob/master/Examples/Evaluation) consuming both Eval libraries. The [Python Eval examples](https://github.com/Microsoft/CNTK/wiki/Evaluate-a-saved-convolutional-network) are also available. 

##Evaluating a model using CNTK.exe
Using the CNTK executable for evaluation has the following advantages:
###CPU/GPU capability
Like training, CNTK can leverage the GPU during evaluation. Refer to the [Config File Overview](./Config-file-overview) page for more details.
###Readers (and their transformations)    
Similar to model training, the reader plugins (e.g. ImageReader) may perform some data transforms on the input data prior to feeding it to the network during training. These transforms are not part of CNTK (per se), but of the readers. In order to feed the same *transformed* data during evaluation, the transformations need to occur prior to feeding. When evaluating using the CNTK executable, the same reader (as used during evaluation) can be used, and thus the same transformation can be applied. As we will cover later in this page, when using the programmatic approach, these transforms will need to be performed programmatically outside of evaluation engine prior to submitting the data for evaluation (assuming the model was trained with transformed data).    
###Model tweaking
When using CNTK for evaluation, there is a possibility of modifying the model's layout using BrainScript. This enables additional capabilities, such as exposing hidden layers for evaluation. Refer to the BrainScript page for more information.    

Using the CNTK executable for evaluation has the following disadvantages:
###Process spin-up time
The CNTK executable (by nature) runs as a process, and thus will take some time to spin up. For services where many requests need to be dynamically processed, the better option would be to use the Evaluation Library in a service.
###File based
The CNTK executable reads the input data from file(s) and writes the output data to a file. For services running in the cloud, this may cause some performance issues.

**Note: If you do go the route of evaluating a CNTK model with the CNTK executable, make sure your parameters are adequate for the evaluation. In particular specifying an appropriate size for the MiniBatchSize. Please refer to the [[Troubleshoot CNTK]] page for more information.**

##Evaluating a model programmatically 
Currently CNTK provides 2 types of interfaces to evaluate a model programmatically.
* [Eval V1 Library](./CNTK-EvaluationV1-Overview.md). This interface can be used to evaluate CNTK V1 [model format](./CNTK-Evaluation-Overview.md#cntk-model-file-format). The Eval V1 library is available in C++ (on Windows and Linux) and C# (on Windows only).
* [Eval V2 Library](./CNTK-EvaluationV2-Overview.md). This interface can be used to evaluate both CNTK V1 and V2 [model format](./CNTK-Evaluation-Overview.md#cntk-model-file-format). The Eval V2 library is currently available in C++ and Python (both on Windows and Linux). The C# support is currently under development. 

##CNTK model file format
CNTK allows users to save a model into a file for future use. It can be done by specifying "modelPath" in the config file when using BrainScript or cntk.exe, or by calling [save_model](https://www.cntk.ai/pythondocs/graph.html#cntk.ops.functions.Function.save_model) in python, or [SaveModel](https://github.com/Microsoft/CNTK/blob/master/Source/CNTKv2LibraryDll/API/CNTKLibrary.h) in C++ when using [CNTK Library API](https://github.com/microsoft/cntk/wiki/CNTK-Library-API).
 
CNTK can save a model in two file formats.
* The legacy V1 model format. This format is used by BrainScript with cntk.exe to save a model, or by [CNTK Library API](https://github.com/microsoft/cntk/wiki/CNTK-Library-API) when the parameter `use_legacy_format` of [save_model](https://www.cntk.ai/pythondocs/graph.html#cntk.ops.functions.Function.save_model) in python, or `useLegacyModelFormat` of [SaveModel](https://github.com/Microsoft/CNTK/blob/master/Source/CNTKv2LibraryDll/API/CNTKLibrary.h) is set to `true`.
* The protobuf-based V2 Model Format. A model is saved in this format by [CNTK Library API](https://github.com/microsoft/cntk/wiki/CNTK-Library-API) when the parameter `use_legacy_format` of [save_model](https://www.cntk.ai/pythondocs/graph.html#cntk.ops.functions.Function.save_model) in python, or `useLegacyModelFormat` of [SaveModel](https://github.com/Microsoft/CNTK/blob/master/Source/CNTKv2LibraryDll/API/CNTKLibrary.h) is set to `false`.

The following table presents an overview of which model format is created or consumed by which CNTK binary.

|                       |Model Creation  | Model Evaluation |
|:----------------------|:---------------|:-----------------|
|Legacy V1 model format | BrainScript with CNTK.exe; or V2 Library API when useLegacyModelFormat=true (by default)| [C++](./Native-evaluation-interface), [C# Evaluation interface](./Managed-evaluation-interface), [Nuget Package](./NuGet-Package); or [CNTK Library API](https://github.com/microsoft/cntk/wiki/CNTK-Library-API)
|Protobuf-based V2 model format| V2 Library API when useLegacyModelFormat=false | [CNTK Library API](https://github.com/microsoft/cntk/wiki/CNTK-Library-API)
   
###Eval samples in CNTK binary download package for Windows
The CNTK binary download package for Windows also includes samples for using the eval library in C++ and C#. 
To download this package please see the [CNTK Releases page](https://github.com/Microsoft/CNTK/releases).

Under the `Examples\Evaluation` folder there are some code samples demonstrating how to use the CNTK Evaluation library in C++ and C#. You need Visual Studio 2013 update 5 for using these samples. 

The solution file `EvalClients.sln` in this folder can be used to build and run samples. It contains the following projects. It should be noted that these samples should be built for the 64-bit target plaform, and require dependent libs/dlls (EvalDll.dll or CNTKLibrary-2.0.dll) be available in $(SolutionDir)..\\..\cntk. In order to run the program, 
the directory containing EvalDll.dll and other dependent dlls, usually the $(SolutionDir)..\\..\cntk\, should be included in the PATH environment variable
- `CPPEvalClient`: this is the sample for using the C++ eval library. The sample should be with the release configuration. After a successful build, the executable CPPEvalClient.exe is 
saved under the $(SolutionDir)..\\..\$(Platform)\CPPEvalClient.$(Configuration)\ folder, e.g. ..\\..\X64\CPPEvalClient.Release\. .

- `CPPEvalExtendedClient`: this is the sample for using the C++ eval extended interface to evalute RNN model. It needs the EvalDll.lib library located in 
$(SolutionDir)..\\..\cntk for building. The sample should be built for the 64-bit target platform and with the release configuration. After a successful build, 
the executable CPPEvalExtendedClient.exe is saved under the $(SolutionDir)..\\..\$(Platform)\CPPEvalExtendedClient.$(Configuration)\ folder, e.g. ..\\..\X64\CPPEvalExtendedClient.Release\. In order to run the program, the directory containing EvalDll.dll and other dependent dlls, usually the $(SolutionDir)..\\..\cntk\, should be included in the PATH environment variable.

- `CSEvalClient`: this is the sample for using the C# eval library. The sample uses the [CNTK Evaluation Nuget Package](https://www.nuget.org/packages/Microsoft.Research.CNTK.CpuEval-mkl/) 
and must be built for the 64-bit target. The executable CSEvalClient.exe is saved under the folder $(SolutionDir)..\\..\$(Platform)\CSEvalClient.$(Configuration)\ folder, e.g. ..\\..\X64\CSEvalClient.Release\. 

- `CPPEvalV2Client`: this is the sample showing how to use C++ Eval V2 library to evaluate a model. It can load models that are saved in both CNTK V1 and V2 model file format. It needs the CNTKLibrary-2.0.dll library located in $(SolutionDir)..\\..\cntk for building. The sample should be built for the 64-bit target platform and with the release configuration. After a successful build, the executable CPPEvalV2Client.exe is saved under the $(SolutionDir)..\\..\$(Platform)\CPPEvalV2Client.$(Configuration)\ folder, e.g. ..\\..\X64\CPPEvalV2Client.Release\. In order to run the program, the directory containing CNTKLibrary-2.0.dll and other dependent dlls, usually the $(SolutionDir)..\\..\cntk\, should be included in the PATH environment variable.

The python example .....

If you want to use the CNTK evaluation library in your project, please follow the project settings in [EvalClients.sln](https://github.com/Microsoft/CNTK/blob/master/Examples/Evaluation/EvalClients.sln) to configure your own projects. 

