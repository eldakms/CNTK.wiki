The CNTK library on Windows is currently available in C++, C# and Python. 

## Using the CNTK Library C# API 
The CNTK Library C# Eval API provides a managed (.Net) library for evaluation of CNTK models on CPU and GPU. The Nuget package CNTK.CPUOnly is for evaluation on CPU, and the CNTK.GPU is for evalution on devices with GPU.  These Nuget packages are available at Nuget.org (search for CNTK). Please refer to the [CNTK Library NuGet Package](./CNTK-Library-NuGet) page for details on how to get started with CNTK Library and NuGet.

The CNTK Library C# Eval API allows you to load pre-trained models onto the specified device (CPU or GPU), retrieve model inputs and outputs information, prepare your input data for evaluation. It supports both dense and one-hot vector fomrat data. The input data can be a single sample data, batch of multiple samples, a sequence of data, and a batch of sequences with variable lengeth. A detailed description about batch and sequence can be found at the page [CNTK Concepts](https://www.cntk.ai/pythondocs/sequence.html#cntk-concepts) After evaluation, the API provides convenient methods to get result of data, either in dense or one-hot format (The support for spase format will be avaialble soon)

The CNTK Library C# Eval API is described in the [CNTK Library Managed API](./CNTK-Library-Managed-API) page.

There are several [examples](https://github.com/Microsoft/CNTK/blob/master/Examples/Evaluation/CNTKLibraryCSEvalCPUOnlyExamples/CNTKLibraryCSEvalExamples.cs) inside the [CNTKLibraryEvalExamples](https://github.com/Microsoft/CNTK/blob/master/Examples/Evaluation/CNTKLibraryEvalExamples.sln) project shows how to evaluate a model in C#. Please see the [Eval Examples](./CNTK-Eval-Examples) page for how to build and run examples.

If you do not want to use NuGet Package, you can add CNTKLibraryManaged-2.0.dll as reference to your project. Please make sure in this case that the path to CNTKLibraryManaged-2.0.dll and its [dependencies](./EvalDLL-Evaluation-on-Windows#shipping-CNTK-library-with-your-windows-application) are included in the search path of dlls for your application.

## Using the C++ CNTK Library API for evaluation
The follow steps describe how to use the C++ CNTK Library for model evaluation.   
       
1. Link the CNTKLibrary-2.0.lib import library into the application.
2. Include the evaluation header file "CNTKLibrary.h"    
3. Load the model by calling CNTK::Function::LoadModel(). 
4. Clone the model by calling CNTK::Function::Clone(), if sharing model parameters among threads is desired.   
5. Prepare input data and call CNTK::Forward() for evaluation.    
6. Get output data from evaluation results.

The CNTK source code solution contains a C++ example [CPPEvalV2Client](https://github.com/Microsoft/CNTK/blob/master/Examples/Evaluation/CPPEvalV2Client) which illustrates the usage pattern above. It also shows how to leverage multi-threading and model parameter sharing during evaluation. Please make sure the path to CNTKLibrary-2.0.dll and its [dependencies](./CNTK-Library-Evaluation-on-Windows#shipping-CNTK-library-with-your-windows-application) are included in the search path of dlls for your application. The [Eval Examples](./CNTK-Eval-Examples) page provides detailed steps about building and running examples.

For details on C++ CNTK Library API for evaluation, please refer to the [CNTK Library Evaluation Interface](./Native-CNTK-Library-Eval-Interface) page in this wiki.

## Shipping CNTK Library with your Windows application
If you own application uses CNTK Library C++ API you need to distribute these DLLs with your application:
* CNTKLibrary-2.0.dll
* Math.dll
* libiomp5md.dll
* mkl_cntk_p.dll
* PerformanceProfilerDll.dll

If you use the C# Library, besides dlls mentioned above, you need to additionally include the foloowing DLLs:
* CNTKLibraryManaged-2.0.dll
* CNTKLibraryCSBinding.dll

For using GPU, you need in addtion to include the following CUDA releated DLLs:
* cublas64_80.dll
* cudart64_80.dll
* cudnn64_5.dll
* curand64_80.dll
* cusparse64_80.dll

All these dlls can be found in the CNTK binary release version, see the [CNTK Releases page](https://github.com/Microsoft/CNTK/releases).

## Using Python
You can use Python to evaluate a pre-trained model. Examples can be found [here](./Evaluate-a-saved-convolutional-network).