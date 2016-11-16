## Overview
The Eval V2 Library is based on [CNTK Library API](https://github.com/microsoft/cntk/wiki/CNTK-Library-API). It can be used to evaluate both the CNTK V1 and V2 model format. The Eval V2 Library is currently available in C++ and Python (on Windows and Linux). The C# library is currently being developed and will be available soon. 

New features of the Eval V2 library include
* Support both CPU and GPU device.
* Support evaluation of multiple evaluation requests in parallel by multi-threading.
* Share model parameters among multiple threads if the same model is loaded. This could significantly reduce memory usage when running evaluation in a service environment. 

The CNTK evaluation V2 library is currently available in C++ and Python. The C# library is under development and will be available soon.
* [Evaluating a model using Eval V2 API on Windows](./CNTK-Eval-V2-on-Windows)
* [Evaluating a model using Eval V2 API on Linux](./CNTK-Eval-V2-on-Linux)
* [Evaluating a model using Python](./Evaluate-a-saved-convolutional-network)

