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
Here the variables are set to scalar numeric values and are used as [parameters](./NDL-Usage-Example#parameters) in the NDL Functions. These values are the dimensions of the data samples, hidden layers, and labels used in training. This particular setup is for the [MNIST dataset](http://yann.lecun.com/exdb/mnist/), which is a collection of images that contain 784 pixels each. Each image is a handwritten digit (0-9), so there are 10 possible labels that can be applied to each image. The hidden matrix dimension is determined by the user depending on his/her needs.
### Parameters
### Inputs
### Computation
### Top Layer
### Back Propagation
### Error Prediction
### Defining special nodes
