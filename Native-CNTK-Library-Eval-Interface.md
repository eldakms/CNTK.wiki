The C++ CNTK Library for Evaluation is based on [CNTK Library API](https://github.com/microsoft/cntk/wiki/CNTK-Library-API). The following methods are used to evaluate a model.

***
`static FunctionPtr CNTK::Function::LoadModel(const std::wstring& modelFile, const DeviceDescriptor& computeDevice)`

This method loads a model file and returns the pointer to the Function that represents the loaded model. A Function in CNTK denotes a computation graph composed of primitive Functions or composite functions with zero or more input arguments and one or more outputs. The `modelFile` is the model file path. The `computeDevice` specifies the device to run evaluation.
	
***
`BackPropStatePtr CNTK::Funciton::Forward(const std::unordered_map<Variable, ValuePtr>& arguments, std::unordered_map<Variable, ValuePtr>& outputs, const DeviceDescriptor& computeDevice = DeviceDescriptor::UseDefaultDevice(), const std::unordered_set<Variable>& outputsToRetainBackwardStateFor = {})`

This method starts evaluaiton of the 'this' Function representing the model with specificed parameters. The `arguments` contains values of all input variables required for evaluation, and the `outputs` store the values of output variables. The storage of output values can either be pre-allocated by the caller, or by the system if the ValuePtr mapping is passed as null by the caller. The optional `outputsToRetainBackwardStateFor` parameter is not relevant for evaluation. The method returns a `BackPropState` object which can be ignored by evaluation too. 

***
`FunctionPtr CNTK::Function::Clone(ParameterCloningMethod parameterCloneMethod, const std::unordered_map<Variable, Variable>& replacements) const`

This method clones 'this' Function. For evaluation, this method is called to create a cloned Function which can then be used by another thread to evaluate the same model. For this purpose, the `parameterCloneMethod` is set to its default value `cloned`. The parameter `replacements` specifies any variable replacements that are applied in the cloned Function instance, and is usually not needed for evaluation. 

Please refer to [CNTKLibrary.h](https://github.com/Microsoft/CNTK/blob/master/Source/CNTKv2LibraryDll/API/CNTKLibrary.h) for details of data types used by the functions above. We are currently also working on convenience methods to simply usage of CNTK Library for evaluation. 

## Examples
The [CNTKLibraryCPPEvalExamples](https://github.com/Microsoft/CNTK/tree/master/Examples/Evaluation/CNTKLibraryCPPEvalExamples) program demonstrates the usage of CNTK Library for evaluation. This sample also shows how to do multiple evaluations in parallel using multiple threads and share model parameters among threads. 
