# Network Description Language (NDL) Usage Example
This section provides an example showing how to use NDL.  
See also [NDL Reference](./NDL-Programming-Reference/)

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
Here the *variables* are set to scalar numeric values and are used as [parameters](./NDL-Usage-Example#parameters) in the NDL Functions. These values are the dimensions of the data samples, hidden layers, and labels used in training. This particular setup is for the [MNIST dataset](http://yann.lecun.com/exdb/mnist/), which is a collection of images that contain 784 pixels each. Each image is a handwritten digit (0-9), so there are 10 possible labels that can be applied to each image. The hidden matrix dimension is determined by the user depending on his/her needs.

### Parameters
*Parameters* are matrices that constitute the learned model upon completion of training. The model parameter matrices are used to modify the sample data into the desired output data and are updated as a part of the learning process. The example network above contains the following parameters:
```
B0=Parameter(HDim)  
W0=Parameter(HDim, SDim)
```
These lines setup the parameters that will be trained. ```W0``` is the weight matrix and ```B0``` is the bias matrix. Parameters are matrices, and have two dimension parameters. If only one dimension is given the other dimension is assumed to be a ‘1’. By default Parameters are initialized with uniform random numbers, but other options exist (see NDL Function definitions !!!)
### Inputs
*Inputs* into the network are defined by the sample data and the labels associated with the samples:
```
features=Input(SDim)
labels=Input(LDim)
```
The ```features``` input will have the dimensions of the sample data, and the ```labels``` input will have the dimensions of the labels. The variable names are chosen for convenience and generally could be any valid variable name.    
### Computation
### Top Layer
### Back Propagation
### Error Prediction
### Defining special nodes
