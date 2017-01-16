The CNTK library on Windows is currently available in C++, C# and Python. 

## Using the CNTK Library C# API 
The CNTK Library C# Eval API provides a managed (.Net) library for evaluation of CNTK models on CPU and GPU. The Nuget package CNTK.CPUOnly is for evaluation on CPU, and the CNTK.GPU is for evalution on devices with GPU.  These Nuget packages are available at Nuget.org (search for CNTK). Please refer to the [CNTK Library NuGet Package](./CNTK-Library-NuGet) page for details on how to get started with CNTK Library and NuGet.

The CNTK Library C# Eval API allows you to load pre-trained models onto the specified device (CPU or GPU), retrieve model inputs and outputs information, prepare your input data for evaluation. It supports both dense and one-hot vector fomrat data. The input data can be a single sample data, batch of multiple samples, a sequence of samples, or a batch of sequences with variable lengeth. A detailed description about batch and sequence can be found at the page [CNTK Concepts](https://www.cntk.ai/pythondocs/sequence.html#cntk-concepts). After evaluation, the API provides convenient methods to get evaluation results, either in dense or one-hot format (The support for spase format will be avaialble soon).

The usual steps for model evaluation in C# include:
1. Install the appripriate Nuget package (CPU or GPU depending on usage) to your. Details are described in [CNTK Library NuGet Package](./CNTK-Library-NuGet).
2. Load the model by calling [Function.LoadModel()](./CNTK-Library-Managed-API). The returned value is a [`Function`](./CNTK-Library-Managed-API) instance referring to the loaded model.
3. If neded, get inputs and outputs of the loaded model by calling the properties [`Arguments`](./CNTK-Library-Managed-API), [`Output`](./CNTK-Library-Managed-API) or [`Outputs`](./CNTK-Library-Managed-API) of the [`Function`](./CNTK-Library-Managed-API) instance returned by LoadModel(). The inputs and outputs are represented as [`Variable`](./CNTK-Library-Managed-API). Further information about each individual inputs or outputs, e.g. [`Name`](./CNTK-Library-Managed-API) or [`shape`](./CNTK-Library-Managed-API) can be found by calling corresponding properties of [`Variable`](./CNTK-Library-Managed-API).   
4. For each input, prepare input data for evaluation. Depending on usage, input data might consist of a single sample data, batch of multiple samples, a sequence of samples, or a batch of sequences with variable legnth. Regarding storage, the input data can be the dense format, or the one-hot vector format (the sparse format will be added soon). The `Value` object is used to represent the input data with different contents and format. There are different methods provided to easily create the `Value` object from plain user data.

   * [`CreateBatch()`](./CNTK-Library-Managed-API) creates a Value object containing a batch of single or multiple samples.
   * [`CreateSequence()`](./CNTK-Library-Managed-API) creates a Value object containing a sequence if multiple samples. It is possible to specify whether this sequence is a new sequence or continuation of a previous sequence at the same index in the sequences list from a previous call to this method.
   * [`CreateBatchOfSequence()`](./CNTK-Library-Managed-API) creates a Value object containting a batch of sequences. Each sequence consists of variable length of samples. consiis used to create.  
   All the methods above support both the dense and the one-hot vector format.   

5. Calling the [`Evaluate()`](./CNTK-Library-Managed-API) method of the [`Function`](./CNTK-Library-Managed-API) instance returned by LoadModel() to start model evaluation. The parameters of the `Evaluate()` method include the input map `arguments`, which describes the input `Variables` and their assoicated `Values`, the output map `outputs`, which describes the the output `Variables` and their associated `Values`. The caller may specify the `Value` object for storing the output or pass `null` in which case CNTK Library allocates the actual storage for the output value. In both cases, on return the `Value` object contains the result of the corresponding output of the `Function`. In addition, the parameter `computeDevice` specifies the device on which the compuation is executued. It should be aligned with the device on which the model is loaded.
6. After evaluation, calling the [`CopyVariableTo()`](./CNTK-Library-Managed-API) method of the output `Value` to get the results in plain data format. The [`CopyVariableTo()`] copies the data stored in the `Value` object into the the buffer provided by users as a list of sequences with variable length. 

The CNTK Library C# Eval API is described in the [CNTK Library Managed API](./CNTK-Library-Managed-API) page.

There are several [examples](https://github.com/Microsoft/CNTK/blob/master/Examples/Evaluation/CNTKLibraryCSEvalCPUOnlyExamples/CNTKLibraryCSEvalExamples.cs) inside the [CNTKLibraryEvalExamples](https://github.com/Microsoft/CNTK/blob/master/Examples/Evaluation/CNTKLibraryEvalExamples.sln) project shows how to evaluate a model in C#. Please see the [Eval Examples](./CNTK-Eval-Examples) page for how to build and run examples.

If you do not want to use NuGet Package, you can add CNTKLibraryManaged-2.0.dll as reference to your project. Please make sure in this case that the path to CNTKLibraryManaged-2.0.dll and its [dependencies](./EvalDLL-Evaluation-on-Windows#shipping-CNTK-library-with-your-windows-application) are included in the search path of dlls for your application.

## Using the C++ CNTK Library API for evaluation
The following steps describe how to use the C++ CNTK Library for model evaluation.   
       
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