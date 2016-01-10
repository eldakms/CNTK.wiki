# Network Description Language (NDL) Usage Example
This section provides an example showing how to use NDL.  
See also [NDL Reference](https://github.com/Microsoft/CNTK-Docu-Private/wiki/NDL-Programming-Reference/)

## Example of Network Definition
Below is a simple Neural Network that consist of two layers.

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
