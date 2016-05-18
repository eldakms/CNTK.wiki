In CNTK, custom networks are described using the CNTK network description language "BrainScript." Likewise, networks descriptions are called brain scripts.

BrainScript provides a simple way to define a network in a code-like fashion, using variables, primitive and self-defined functions, nested blocks, and other well understood concepts. It looks similar to a scripting language in syntax.

We start with an BrainScript example below. See further network-description Wiki pages for more details.

### Example Network Definition
Below is a simple Neural Network that consist of two layers.
```
SDim = 784  
HDim = 256  
LDim = 10  

features = Input (SDim, tag='feature') 
labels   = Input (LDim, tag='label') 

W0 = Parameter (HDim, SDim) ; b0 = Parameter (HDim, 1)  
W1 = Parameter (LDim, HDim) ; b1 = Parameter (LDim, 1)

r = RectifiedLinear (W0 * features + b0)
z = W1 * r + b1 
 
P    = Softmax (z, tag='output')
ce   = CrossEntropyWithSoftmax (labels, z, tag='criterion')
errs = ErrorPrediction         (labels, z, tag='evaluation')
```  

### Expressions
BrainScript expressions are written as in most popular languages. The simples expressions are literals, e.g. numbers and strings. An example is `W1 * r + b`, where `*` refers to a scalar, matrix, or tensor product. Another example is a function invocation, e.g. `RectifiedLinear (.)`.

BrainScript is a dynamically-typed language. An important expression type is the record, defined using the `[ ]` syntax, e.g. `[ x = 13 ; y = 42 ]`, whose elements are accessed by the dot syntax, e.g. `r.x`. In addition to the usual operators, BrainScript has conditional expressions (`if c then t else f`), array expressions, and simple lambdas. Lastly, to interface with the CNTK C+++ code, BrainScript can directly instantiate a limited set of C++ objects, predominantly the ComputationNode that computational networks are composed of. For more details, see [[Expressions]].

Note: The now deprecated `NDLNetworkBuilder` version only supported function-invocation syntax; e.g., one would have to write `Plus (Times (W1, r), b1)`.

### Variables
Variables can hold any expression (number, string, record, array, lambda, CNTK C++ object), and are substituted when used in an expression. The network definition above starts from:
```
SDim = 784  
HDim = 256  
LDim = 10  
```
Here the *variables* are set to scalar numeric values and are used as parameters in the NDL Functions. These values are the dimensions of the data samples, hidden layers, and labels used in training. This particular setup is for the [MNIST dataset](http://yann.lecun.com/exdb/mnist/), which is a collection of images that contain 784 pixels each. Each image is a handwritten digit (0-9), so there are 10 possible labels that can be applied to each image. The hidden matrix dimension is determined by the user depending on his/her needs.

Variables are actually always record members (the outer BrainScript block is a record); record members behave the same as variables.

### Parameters
*Parameters* are tensors that constitute the learned model upon completion of training. The model parameter tensors are used in transforming the input sample data into the desired output, and are updated by the learning process. The example network above contains the following matrix parameters:
```
W0 = Parameter (HDim, SDim)
b0 = Parameter (HDim, 1)  
```
In this case, `W0` is the weight matrix and `b0` is the bias vector. The `Parameter()` primitive instantiates a matrix, and has two dimension parameters. A vector can be declared as a matrix with 1 column. Alternatively, parameter tensors of arbitrary-rank are instantiated using `ParameterTensor()`.

By default, Parameters are initialized with uniform random numbers, but other options exist (see [[NDL Functions]]).

### Inputs
*Inputs* into the network are defined by the sample data and the labels associated with the samples:
```
features = Input (SDim, tag='feature')
labels   = Input (LDim, tag='label')
```
The `features` input will have the dimensions of the sample data, and the `labels` input will have the dimensions of the labels. The `tag` declares these two variables to be of a special type that receives input from outside the network, from the reader. The variable names are expected to match corresponding entries in the reader definition.    

### Computation
The *Computation* portion of the network gets the product of the weight matrix and the features matrix and adds on the bias. This example uses matrix product and addition, and the primitive for the energy function `RectifiedLinear()`:
```
r = RectifiedLinear (W0 * features + b0)
z = W1 * r + b1 
```
Another example of an energy function is `Sigmoid()`, see [[NDL Functions]].

### Network Outputs
The *Outputs* of the network normally include a probability (such as the posterior probability of a class given its input; note that the unnormalized log posterior 'z' can often be used for classification directly). Outputs also include the criteria for supervised learning and error counting. This network uses category labels, which are represented as one-hot vectors. For the MNIST example these will appear as an array of 10 floating point values, all of which are zero except for the proper label category which is *1.0*.

```
ce = CrossEntropyWithSoftmax( labels, z)
```

Networks will often use `SoftMax()` function to obtain the probabilities for each label. The error between the actual and the probability is then computed using `CrossEntropy()`. In CNTK these two actions can be combined in one function for efficiency. `CrossEntropyWithSoftmax()` function takes the input, computes the `SoftMax()` function, calculates the error from the actual value using cross-entropy, and that error signal is used to update the parameters in the network via back propagation. Hence, in the example above, `P` is not used during training; but will be needed for using the network (in many cases, `z` is sufficient for classification; in that case, `z` itself should be tagged as an `output`).

### Back Propagation
CNTK does not require to specify any additional parameters for the back propagation portion of the network. In our example we use *Stochastic Gradient Descent (SGD)* as the learning algorithm. Each function in CNTK also has a derivative counterpart function, and the system automatically performs the back propagation update of the network parameters. This is not visible to the user.

### Error Prediction
In addition to the training criterion, predicted error rates are often computed during the training phase to validate improvement of the system as the training is going further. This is handled in CNTK using the following function:
```
errs = ErrorPrediction (labels, z)
```
The probabilities produced by the network are compared to the actual label and the error rate is computed. This is generally displayed by the system. Though this is useful, it is not mandatory to use `ErrorPrediction`.

### Special Nodes
Special nodes have additional "magic" semantics understood by the system. These are denoted by the optional `tag` parameter, in our example `features` and `labels` for inputs, `output` for the probability, and `criterion` and `evaluation` for our criteria.

An alternative to the `tag` syntax is to define the following 5 variables, which allow multiple nodes of each type. The values are arrays, the values should be separated by a colon. For example,
```
featureNodes = (features)
labelNodes = (labels)
criteriaNodes = (ce)
evalNodes = (errs)
outputNodes = (z:P)
```
would declare both `z` and `P` as outputs.

(Note: The deprecated NDLNetworkBuilder required the array elements to be separated by commas instead.)
