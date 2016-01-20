The Network Description Language (NDL) of the Computational Network ToolKit (CNTK) provides a simple way to define a network in a code-like fashion. It contains variables, and Macros, and other well understood concepts. It looks similar to a scripting language in syntax, however it is not a programming “language”, but rather simple way to define a network.

We start with an example showing how to use NDL below. See [[NDL Programming Reference]] and further NDL wiki pages for more details.

## Example of Network Definition
Below is a simple Neural Network that consist of two layers.
```
SDim=784  
HDim=256  
LDim=10  

B0=Parameter(HDim)  
W0=Parameter(HDim, SDim)  

features=Input(SDim)  
labels=Input(LDim)  

Times1=Times(W0, features)    
Plus1=Plus(Times1, B0)    
RL1=RectifiedLinear(Plus1)  
B1=Parameter(LDim, 1)  
W1=Parameter(LDim, HDim)  
Times2=Times(W1, RL1)  
Plus2=Plus(Times2, B1) 
 
CrossEntropy=CrossEntropyWithSoftmax(labels, Plus2)  
ErrPredict=ErrorPrediction(labels, Plus2)  

FeatureNodes=(features)  
LabelNodes=(labels)  
CriteriaNodes=(CrossEntropy)  
EvalNodes=(ErrPredict)  
OutputNodes=(Plus2)
```  
### Variables
Variable names can be any alphanumeric string (starting with a letter) and are case-insensitive. The network definition above starts from:
```
SDim=784  
HDim=256  
LDim=10  
```
Here the *variables* are set to scalar numeric values and are used as parameters in the NDL Functions. These values are the dimensions of the data samples, hidden layers, and labels used in training. This particular setup is for the [MNIST dataset](http://yann.lecun.com/exdb/mnist/), which is a collection of images that contain 784 pixels each. Each image is a handwritten digit (0-9), so there are 10 possible labels that can be applied to each image. The hidden matrix dimension is determined by the user depending on his/her needs.

### Parameters
*Parameters* are matrices that constitute the learned model upon completion of training. The model parameter matrices are used to modify the sample data into the desired output data and are updated as a part of the learning process. The example network above contains the following parameters:
```
B0=Parameter(HDim)  
W0=Parameter(HDim, SDim)
```
These lines setup the parameters that will be trained. `W0` is the weight matrix and `B0` is the bias matrix. Parameters are matrices, and have two dimension parameters. If only one dimension is given the other dimension is assumed to be a ‘1’. By default Parameters are initialized with uniform random numbers, but other options exist (see [[NDL Functions]]).

### Inputs
*Inputs* into the network are defined by the sample data and the labels associated with the samples:
```
features = Input(SDim)
labels = Input(LDim)
```
The `features` input will have the dimensions of the sample data, and the `labels` input will have the dimensions of the labels. The variable names are chosen for convenience and generally could be any valid variable name.    

### Computation
The *Computation* portion of the network gets the product of the weight matrix and the features matrix and adds on the bias. It uses the matrix operators `Times()` and `Plus()`:
```
Times1 = Times(W0, features)
Plus1 = Plus(Times1, B0)
RL1 = RectifiedLinear(Plus1)
```
Following this computation we apply the energy function, in this case `RectifiedLinear()` to the product. `Sigmoid()` function is also available (see [[NDL Functions]]).

### Top Layer
The *Top Layer* in a network is where the neural network produces the probabilities that correspond to the labels provided in the supervised learning. This network uses category labels, for the MNIST example these will appear as an array of 10 floating point values, all of which are zero except for the proper label category which is *1.0*:

```CrossEntropy = CrossEntropyWithSoftmax(labels, Plus2)```

Networks will often use *SoftMax* function to obtain the probabilities for each label. The error between the actual and the probability is then computed using *CrossEntropy*. In CNTK these two actions can be combined in one function for efficiency. `CrossEntropyWithSoftmax()` function takes the input, computes the *SoftMax* function, calculates the error from the actual value using *CrossEntropy* and that error signal is used to update the parameters in the network via back propagation.

### Back Propagation
CNTK does not require to specify any additional parameters for the back propagation portion of the network. In our example we use *Stochastic Gradient Descent (SGD)* as the learning algorithm. Each function in CNTK also has a derivative counterpart function and the system automatically performs the back propagation update of the network parameters. 

### Error Prediction
Predicted error rates are often computed during the training phase to validate improvement of the system as the training is going further. This is handled in CNTK using the following function:
```
ErrPredict = ErrorPrediction(labels, Plus2)
```
The probabilities produced by the network are compared to the actual label and the error rate is computed. This is generally displayed by the system. Though this is useful, it is not mandatory to use `ErrorPrediction`, and this can be left out of the network if desired.

### Defining special nodes
After defining the network, it is important to let CNTK know where the special nodes are. For example, the input nodes (*features* and *labels* in our example), the output nodes, evaluation nodes and Top Layer Criteria nodes. CNTK supports multiple nodes of each type, so the values are arrays. The array syntax is comma separated variable names surrounded by parenthesis:
```
FeatureNodes = (features)
LabelNodes = (labels)
CriteriaNodes = (CrossEntropy)
EvalNodes = (ErrPredict)
OutputNodes = (Plus2)
```

