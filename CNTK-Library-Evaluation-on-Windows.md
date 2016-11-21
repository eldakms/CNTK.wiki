The CNTK library on Windows is currently available in C++ and Python. The C# library is under development.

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
If you own application uses CNTK Eval V2 library you need to distribute these DLLs with your application:
* CNTKLibrary-2.0.dll
* Math.dll
* libiomp5md.dll
* mkl_cntk_p.dll

If you run Eval V2 library on GPU, you also need the following DLLs
* cublas64_75.dll
* cudart64_75.dll
* cudnn64_75.dll
* curand64_75.dll
* cusparse64_75.dll

All these dlls can be found in the CNTK binary release version, see the [CNTK Releases page](https://github.com/Microsoft/CNTK/releases).

## Using Python
You can use Python to evaluate a pre-trained model. Examples can be found [here](./Evaluate-a-saved-convolutional-network).