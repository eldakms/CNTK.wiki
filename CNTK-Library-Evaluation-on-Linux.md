The CNTK Library on Linux is provided as C++ and Python library.

**IMPORTANT!** Before reading further you may want to get familiar with [the naming scheme of CNTK Shared Library files](https://github.com/Microsoft/CNTK/wiki/CNTK-Shared-Libraries-Naming-Format).  

## Using C++
The usage pattern on Linux is the same as that on Windows.  
   
The evaluation library, `libCntk.Core`, can be found under `cntk/lib` in the CNTK binary package. If you build CNTK from source code, the `libCntk.Core` is available in the `lib` folder of the build directory. 

Any program using the evaluation library needs to link `libCntk.Core` and `libCntk.Math` when compiling the program, for example by specifying
```
-lCntk.Core-<VERSION> -lCntk.Math-<VERSION>
```
as well as appropriate search path for both libraries. (Please refer [here](https://github.com/Microsoft/CNTK/wiki/CNTK-Shared-Libraries-Naming-Format) for CNTK binary naming scheme). Please use [the same compiler version](https://github.com/Microsoft/CNTK/wiki/Setup-CNTK-on-Linux#c-compiler) as that used to build libraries. The [Examples/Evaluation/CNTKLibraryCPPEvalCPUOnlyExamples](https://github.com/Microsoft/CNTK/blob/master/Examples/Evaluation/CNTKLibraryCPPEvalCPUOnlyExamples) and [Examples/Evaluation/CNTKLibraryCPPEvalGPUExamples](https://github.com/Microsoft/CNTK/blob/master/Examples/Evaluation/CNTKLibraryCPPEvalGPUExamples) in the CNTK source code illustrates the usage pattern in Linux. The [Makefile](https://github.com/Microsoft/CNTK/blob/master/Makefile) contains the target CNTKLIBRARY_CPP_EVAL_EXAMPLES showing how to build the example.

For details on the CNTK Library for evaluation, please refer to the [CNTK Library Evaluation Interface](./Native-CNTK-Library-Eval-Interface) page in this wiki.

### Using Python
You can use Python to evaluate a pre-trained model. Examples can be found [here](./Evaluate-a-saved-convolutional-network).