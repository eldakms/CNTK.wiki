## Using Eval V2 API to evaluate a model programmatically on Linux
The CNTK evaluation V2 library on Linux is provided as a C++ and Python. 

### Using C++ Library
The usage pattern on Linux is the same as that on Windows.  
   
The evaluation library, libcntklibrary-2.0.so, can be found under cntk\lib in the CNTK binary package. If you build CNTK from source code, the libcntklibrary-2.0.so is available in the lib folder of the build directory. 

Any program using the evaluation library needs to link libcntklibrary-2.0.so and libcntkmath.so when compiling the program, for example by specifying "-lcntklibrary-2.0 -lcntkmath" as well as appropriate search path for both libraries. Please use [the same compiler version](https://github.com/Microsoft/CNTK/wiki/Setup-CNTK-on-Linux#c-compiler) as that used to build libraries. The [Examples/Evaluation/CPPEvalV2Client](https://github.com/Microsoft/CNTK/blob/master/Examples/Evaluation/CPPEvalV2Client) in the CNTK source code illustrates the usage pattern in Linux. The [Makefile](https://github.com/Microsoft/CNTK/blob/master/Makefile) contains the target EVALV2_SAMPLE_CLIENT showing how to build the example.

For details on the C++ API provided by the libeval.so, please refer to the [C++ Evaluation V1 Interface](./Native-evaluation-v1-interface) page in this wiki.

### Using Python
You can use Python to evalue a pre-trained model. Examples can be found [here](./Evaluate-a-saved-convolutional-network)