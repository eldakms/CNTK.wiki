The CNTK Library Managed Eval API contains the following classes and methods:

## `class Function`

A `Function` denotes a symbolic computation with zero or more input arguments and one or more outputs. A `Function`  may be primitive or composite (comprised of other `Function` instances whose inputs and outputs are wired together). A Function effectively is a computation graph composed of other primitive `Functions` (denoting computation) as nodes and Variable objects (denoting data) as the edges and leaves of the graph.

The `Function` class contains the following peroperties and methods that are relevant to evaluation:
***
`public string Name { get; }`  
Name of this `Function`.
***
`public List<Variable> Arguments { get; }`  
List of all input variables of this `Function` that are not of type Parameter or Constant. These variables are required inputs in order to to compute the outputs of the `Function`. 
***
`public Variable Output { get; }`   
The single output variable of this `Function`, if there is only one. Otherwise an exception is raised. 
***
 `public List<Variable> Outputs { get; }`  
List of all output variables of this `Function`.
***
`public Function LoadModel(string modelFile, DeviceDescriptor computeDevice)`   
Load a `Function` from a model file.  
Parameters:   
* modelFile: the path to the model file.   
* computeDevice: the device on which the `Function` is loaded.   
***
`public void Evaluate(Dictionary<Variable, Value> arguments, Dictionary<Variable, Value> outputs, DeviceDescriptor computeDevice)`  
Evaluates the `Function` using the specified `arguments` as input. It uses provided `input` values correspoinding to each input variable specified in the `arguments` dictionary to compute the outputs of the `Function`. The outputs are stored in the `output` values corresponding to the output variables in the `outputs` dictionary.   
 Parameters:  
* argumenets: the input variables and their values of the `Function`.  
* outputs: store the output values for each output variable. The caller may specify the `Value` object for storing the output or pass `null` in which case CNTK Library allocates the actual storage for the output value. In both cases, on return the `Value` object contains the result of the corresponding output of the `Function`.   
* computeDevice: the device on which the compuation is executued. It should be aligned with the device on which the model is loaded.

## `class Value`
A `Value` is a multi-dimensional array with an optional mask and is the actual data fed into or produced from a computation.

Properties:
***
`public DataType DataType { get; }`  
The data type of the data contained in this `Value` object.
***
`public StroageFormat StorageFormat { get; }` 
The storage format of this `Value`. 
***
`public NDShape Shape { get; }` 
The shape of this `Value`.
***
`public bool IsSparse { get; }` 
A boolean value indicating whether this `Value`contains data in sparse storage format.
***
`public bool IsReadOnly { get; }`  
A boolean value indicating whether this `Value` is read-only
***
`public void CopyFrom(Value Source)`  
Copies the contents of the 'source' `Value` to this `Value`. The shapes of the 'source' Value's data and mask must be identical to this `Value`'s data and mask.
Parameter:
* Source: The source object from which this 'Value' is copied. 
***
`public static Value CreateBatch<T>(NDShape shape, List<T> batch, DeviceDescriptor device, bool readOnly = false)`  
Creates a new `Value` object containing a batch of samples. The number of samples in the batch is `batch.Count/shape.TotalSize`. The created `Value` object contains a copy of the specified `batch` data.
Parameters:  
* shape: the tensor shape of the `Value` object. 
* batch: the data to be contained in the `Value` object. 
* device: on which device the `Value` object should be created.
* readOnly: the `Value` object is read-only if this flag is true. 
***
`public static Value CreateSequence<T>(NDShape shape, List<T> sequence, DeviceDescriptor device, bool readOnly = false)`
Creates a new `Value` object containing a sequence of samples. The created `Value` object contains a copy of the specified `sequence` data. The sequence length is `sequence.Count/shape.TotalSize`.
Parameters: 
* shape: the tensor shape of the `Value` object. 
* sequence: the data to be contained in the `Value` object. 
* device: on which device the `Value` object should be created.
* readOnly: the `Value` object is read-only if this flag is true. 
***
`public static Value CreateSequence<T>(NDShape shape, List<T> sequence, bool seqStartFlag, DeviceDescriptor device, bool readOnly = false)`  
Creates a new `Value` object containing a sequence of samples. The created `Value` object contains a copy of the specified `sequence` data. The seqStartFlag specifies wehther this sequence is a new sequence or continuation of a previous sequence at the same index in the sequences list from a previous call to this method. The number of samples in the `Value` object is `sequence.Count/shape.TotalSize`.
Parameters:   
* shape: the tensor shape of the `Value` object. 
* sequence: the data to be contained in the `Value` object.
* seqStartFlag: `True` indicates that it is a new sequence. `False` means a continuation of a previous sequence.
* device: on which device the `Value` object should be created.
* readOnly: the `Value` object is read-only if this flag is true. 
***
`public static Value CreateBatchOfSequences<T>(NDShape shape, List<List<T>> batchOfSequences, List<bool> seqStartFlags, DeviceDescriptor device, bool readOnly = false)`  
Creates a new `Value` object containing a batch of variable length sequences. The created `Value` object contains a copy of the specified collection `batchOfSequences` data. The number of sequences in the batch is `batchOfSequences.size`. The length of sequence i is `batchOfSequence[i].Count/shape.TotalSize`.
Parameters: 
* shape: the tensor shape of the `Value` object. 
* batchOfSequences: the data to be contained in the `Value` object. The outer `List` represents a collection of sequences with variable length, and the inner `List` represents each individual sequence.   
* seqStartFlags: A collection of boolean value. Each element represent whether the correspoinding sequence in `batchOfSequence` is a new sequence (in case of `true`) or a continuation of a previous sequence (in case of `false`).
* device: on which device the `Value` object should be created.
* readOnly: the `Value` object is read-only if this flag is true.
***
`public static Value CreateBatch<T>(uint dimension, List<uint> batch, DeviceDescriptor device, bool readOnly = false)`
Creates a new `Value` object containing a batch of samples. Each sample is represented by an index value that points to the non-zero value in the one-hot vector of `dimension` elements. The number of samples in the batch is `batch.Count`. 
Parameters:  
* T: the data type of the create `Value` object. Currently, `float` and `double` are supported.
* dimension: the size of dimension of the one-hot vector. 
* batch: the collection of indexes representing the batch of samples. 
* device: on which device the `Value` object should be created.
* readOnly: the `Value` object is read-only if this flag is true. 
***
`public static Value CreateSequence<T>(uint dimension, List<uint> sequence, DeviceDescriptor device, bool readOnly = false)`
Creates a new `Value` object containing a sequence of samples. Each sample is represented by an index value that points to the non-zero value in the one-hot vector of `dimension` elements. The sequence length is `sequence.Count`. 
Parameters:  
* T: the data type of the create `Value` object. Currently, `float` and `double` are supported.
* dimension: the size of dimension of the one-hot vector. 
* sequence: the collection of indexes representing the sequence of samples. 
* device: on which device the `Value` object should be created.
* readOnly: the `Value` object is read-only if this flag is true.
***
`public static Value CreateSequence<T>(uint dimension, List<uint> sequence, bool seqStartFlag, DeviceDescriptor device, bool readOnly = false)`
Creates a new `Value` object containing a sequence of samples. Each sample is represented by an index value that points to the non-zero value in the one-hot vector of `dimension` elements. The seqStartFlag specifies wehther this sequence is a new sequence or continuation of a previous sequence at the same index in the sequences list from a previous call to this method. The sequence length is `sequence.Count`. 
Parameters:  
* T: the data type of the create `Value` object. Currently, `float` and `double` are supported.
* dimension: the size of dimension of the one-hot vector. 
* sequence: the collection of indexes representing the sequence of samples. 
* seqStartFlag: `True` indicates that it is a new sequence. `False` means a continuation of a previous sequence.
* device: on which device the `Value` object should be created.
* readOnly: the `Value` object is read-only if this flag is true.
***
`public static Value CreateBatchOfSequences<T>(uint dimension, List<List<uint>> batchOfSequences, List<bool> seqStartFlags, DeviceDescriptor device, bool readOnly = false)` 
Creates a new `Value` object containing a batch of sequences with variable length of samples. Each sample is represented by an index value that points to the non-zero value in the one-hot vector of `dimension` elements. The number of sequences is `batchOfSequence.Count`. The length of sequence i is `batchOfSequence[i].Count/shape.TotalSize`.
Parameters:  
* T: the data type of the create `Value` object. Currently, `float` and `double` are supported.
* dimension: the size of dimension of the one-hot vector. 
* batchOfSequences: the collection of indexes representing sequences of samples. The outer `List` represents a collection of sequences with variable length, and the inner `List` represents each individual sequence.    
* seqStartFlags: A collection of boolean value. Each element represent whether the correspoinding sequence in `batchOfSequence` is a new sequence (in case of `true`) or a continuation of a previous sequence (in case of `false`).
* device: on which device the `Value` object should be created.
* readOnly: the `Value` object is read-only if this flag is true.
***
`public void CopyVariableValueTo<T>(Variable sampleVariable, List<List<T>> sequences)`                   
Copies the data of the `Value` object into the buffer provided by `sequences`. The `sequences` is a list of sequences with variable length. The number of items contained in the outer list of `sequences` is the number of sequences in the `Value` object. Each element of the outer list represents a sequence. Each sequence,represented by `List<T>`, contains a variable number of samples. Each sample consits of a fixed number of elements with type of 'T'. The number of elements is determined by the shape of `sampleVariable`. The number of samples is sequences[i].Count/sampleVariable.TotalSize. The shape of the variable should match the shape of the `Value` object.
Parameters:
* sampleVariable: denotes the shape and dynamic axes when copying data from this `Value` object to the `sequences`. 
* Sequences: the output buffer used to store the data stored in this `Value` object.
***
`public static void CopyVariableValueTo(this Value value, Variable sampleVariable, List<List<uint>> sequences` 
Copies the data of the `Value` object into the buffer provided by 'sequences'. The 'sequences' is a list of sequences with variable length. The number of items contained in the outer list of 'sequences' is the number of sequences in the `Value` object. Each element of the outer list represents a sequence. Each sequence, represented by List<uint>, contains a variable number of samples. Each sample is represented by an index pointing to the non-zero value in the one-hot vector. The dimension size of the one-hot vector should match that defined in the `sampleVariable`. 
* sampleVariable: denotes the shape and dynamic axes when copying data from this `Value` object to the `sequences`. 
* Sequences: the output buffer used to store the data stored in this `Value` object.

## `class Variable`
Denotes a symbolic entity corresponding to the inputs and outputs of a `Function`.

The properties of Variable that are often used in evaluation include:  
***
`public string Name { get; }`  
Name of this `Variable`.
***
`public NDShape Shape { get; }`  
Shape of this `Variable`.

## `class NDShape`
Denotes a multi-dimensional rectangualar shape.

The following properties are available.
***
`public uint Rank { get; }`  
The rank of this `NDShape`.
***
`public List<uint> Dimensions { get; }`  
The dimensions of this `NDShape`. 
***
`public uint TotalSize { get; }`   
The total size of the rectangular shape that this `Shape` denotes.
***
`public uint this[int key] { get; } `  
Returns the dimenion size of the specified axis.

## `public enum VariableKind`
Enumeration type denoting the kind of a symbolic Variable object
***
`{`        
`Input = 0,`  
`Output = 1,`   
`Parameter = 2,`   
`Constant = 3,`   
`Placeholder = 4`   
`}`   

## `public enum DataType`
Enumeration type denoting data type of symbolic data entities or actual data.
***
`{`    
`Unknown = 0,`   
`Float = 1,`  
`Double = 2`   
`}`   

## `class Axis`
Denotes an Axis of a `Variable`. Besides the static axes corresponding to each of the axes of the `Variable`'s shape, `Variables` of kind 'Input' and any 
'Output' `Variables`  dependent on an 'Input' `Variable` also have 2 additional dynamic axes whose dimensions are known only when the Variable is bound to actual data during compute (viz. sequence axis and batch axis denoting the axis along which multiple sequences are batched)

The following properties are defined in the class `Axis`
***
`public string Name { get; }`  
Name of this `Axis`. 
***
`public bool IsStatic { get; }` 
Returns a boolean value indicating whether this `Axis` corresponds to a static axis.
***
`public bool IsDynamic { get; }`
Returns a boolean value indicating whether this `Axis` corresponds to a dynamic axis.

## `class DeviceDescriptor`
Denotes a computation device instance.

The class `DeviceDescriptor`contains the following properties and methods:
***
`public uint Id { get; }`  
The Id of this device. 
***
`public DeviceKind Type { get; }`  
The DeviceKind of this device.
***
`public static DeviceDescriptor CPUDevice { get; }`  
The `DeviceDescriptor` representing the CPU device on the local system.
***
`public static DeviceDescriptor GPUDevice(uint deviceId)`   
Gets the descriptor of the GPU device on the local system with the specified CUDA device ID.
Parameter:
* deviceId: the CUDA device ID.

## `public enum DeviceKind`
Enumeration type denoting the type of a computation device.
***
`{`      
`CPU,` // A CPU device.   
`GPU`  // A GPU device.   
`}` 





