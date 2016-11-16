##Overview
The Eval V2 Library is based on [CNTK Library API](https://github.com/microsoft/cntk/wiki/CNTK-Library-API). It can be used to evaluate both CNTK V1 Model Format and V2 Model Format. The Eval V2 Library is currently available in C++ and Python (on Windows and Linux). The C# library is currently being developed and will be available soon. 

New features of the Eval V2 libray include
* Support both CPU and GPU device.
* Support evaluation of multiple evaluation requests in parallel by multi-threading.
* Share model parameter among multiple threads if the same model is loaded. This significantly reduces memory usage when running evaluation in service environment. 

##Using Eval V2 Library on Windows
The CNTK evaluation V2 library on Windows is currently available in C++. The C# library is under development.

### Using the C++ library
The usage pattern of the C++ Eval V2 library is the following:   
       
1. Link the CNTKLibrary-2.0.lib import library into the application.
2. Include the evaluation header file "CNTKLibrary.h"    
3. Load the model by calling CNTK::Function::LoadModel(). 
4. Clone the model by calling CNTK::Function::Clone(), if sharing model parameters among threads is desired.   
5. Prepare input data and call CNTK::Forward() for evaluation.    
6. Get output data from evaluation results.

The CNTK source code solution contains a C++ example (named [CPPEvalV2Client](https://github.com/Microsoft/CNTK/blob/master/Examples/Evaluation/CPPEvalV2Client) which illustrates the usage pattern above. It also shows how to leverage multi-threading and model parameter sharing during evaluation. TPlease make sure the path to CNTKLibrary-2.0.dll and its [dependencies](./CNTK-EvaluationV2-Overview#shipping-eval-v2-library-with-your-windows-application) are included in the search path of dlls for your application.

**Note: The Windows C++ project must be compiled with an x64 target configuration platform. The [EvalClients.sln](https://github.com/Microsoft/CNTK/blob/master/Examples/Evaluation/EvalClients.sln) illustrates required project settings. Please also refer to the [[Troubleshoot CNTK]] page for more information.**

###Shipping Eval V2 Libray with your Windows application
If you own application uses CNTK Eval V2 you need to distribute these DLLs with your application:
* CNTKLibrary-2.0.dll
* Math.dll
* libiomp5md.dll
* mkl_cntk_p.dll

If you run Eval library on GPU, you also need the following DLLs
* cublas64_75.dll
* cudart64_75.dll
* cudnn64_75.dll
* curand64_75.dll
* cusparse64_75.dll
* nvml.dll

All these dlls can be found in the CNTK binary release version, see the [CNTK Releases page](https://github.com/Microsoft/CNTK/releases).

###Using Python for evalution
....

##Evaluating a model programmatically in Linux
The CNTK evaluation V2 library in Linux is provided as a C++ and Python. 

###Using C++ Library
The usage pattern on Linux is the same as that on Windows.  
   
The evaluation library, libcntklibrary-2.0.so, can be found under cntk\lib in the CNTK binary package. If you build CNTK from source code, the libcntklibrary-2.0.so is available in the lib folder of the build directory. 

Any program using the evaluation library needs to link libcntklibrary-2.0.so and libcntkmath.so when compiling the program, for example by specifying "-lcntklibrary-2.0 -lcntkmath" as well as appropriate search path for both libraries. Please use [the same compiler version](https://github.com/Microsoft/CNTK/wiki/Setup-CNTK-on-Linux#c-compiler) as that used to build libraries. The [Examples/Evaluation/CPPEvalV2Client](https://github.com/Microsoft/CNTK/blob/master/Examples/Evaluation/CPPEvalV2Client) in the CNTK source code illustrates the usage pattern in Linux. The [Makefile](https://github.com/Microsoft/CNTK/blob/master/Makefile) contains the target EVALV2_SAMPLE_CLIENT showing how to build the example.

For details on the C++ API provided by the libeval.so, please refer to the [C++ Evaluation V1 Interface](./Native-evaluation-v1-interface) page in this wiki.

###using Python