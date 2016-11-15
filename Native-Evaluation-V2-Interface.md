# Eval V2 C++ Library

The Eval V2 C++ Library is based on [CNTK Library API](https://github.com/microsoft/cntk/wiki/CNTK-Library-API. The following methods are used to evaluate a model.

***
`static FunctionPtr CNTK::Function::LoadModel(DataType dataType, const std::wstring& modelFile, const DeviceDescriptor& computeDevice)`
This method loads a model file and returns the pointer to the Function that represents the loaded model. A Function in CNTK denotes a compuation graph composed of primitive Functions or composite functions with zero or more input arguments and one or more outputs. 
	
***
`BackPropStatePtr CNTK::Funciton::Forward(const std::unordered_map<Variable, ValuePtr>& arguments,
                                          std::unordered_map<Variable, ValuePtr>& outputs,
                                          const DeviceDescriptor& computeDevice = DeviceDescriptor::UseDefaultDevice(),
                                          const std::unordered_set<Variable>& outputsToRetainBackwardStateFor = {})`    
This method starts evalutaiton of the 'this' Function represeting the model with specificed parameters. The `arguments` contains values of all input variables required for evaluation, and the `outputs` store the values of output variables. The storage of output values can be pre-allocated by the caller, or by the system if the ValuePtr mapping is passed as null by the caller. The optional 'outputsToRetainBackwardStateFor' parameter is not relevant for evaluation, so its default value is sufficient. The method returns a BackPropState object which can be ignored by evaluation too. 

***
`FunctionPtr CNTK::Function::Clone(ParameterCloningMethod parameterCloneMethod, const std::unordered_map<Variable, Variable>& replacements) const`
This method clones 'this' Function. For evaluation, this method is called in order to create a cloned Function which can then be used by another thread to evaluate the same model. For this purpose, the `parameterCloneMethod` is set to its default value `cloned`. The parameter `replacements` specified any variable replacements that are applied in the cloned Function instance, and is usaully not needed for evaluation. 

Please refer to [CNTKLibrary.h](https://github.com/Microsoft/CNTK/blob/master/Source/CNTKv2LibraryDll/API/CNTKLibrary.h) for details of data types used by the functions above. We are currently also working on convienience methods which simply usage of Eval V2 C++ methods. 

## Example
The [CPPEvalV2Client](https://github.com/Microsoft/CNTK/tree/master/Examples/Evaluation/CPPEvalV2Client) program demonstrates the usage of Eval V2 C++ library. This sample also shows how to do multiple evaluations in parallel using multiple threads and share model parameters among threads. 
