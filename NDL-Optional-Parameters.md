# Network Description Language (NDL) Programming Reference. Optional Parameters

Optional Parameters are a feature that allows additional parameters to be specified for [Functions](./NDL-Functions) and [Macros](./NDL-Macros). While the optional parameters can be specified for any Function or Macro, they are limited to constant values and the underlying Function must support the passed optional parameters, or there is no effect on the network. When used with a Macro, the Macro will have a local variables defined that matches the optional parameter name and value.

## Parameter initialization

In the Network definition from [NDL Usage Example](./NDL-Usage-Example) the following parameter matrices are defined: 
```
B0=Parameter(HDim)  
W0=Parameter(HDim, SDim)
```
where ```W0``` is the weight matrix and ```B0``` is the bias matrix. 

Optional parameters are allow to specify how the functions will be initialized. For instance:
```
B0=Parameter(HDim, init=zero)
W0=Parameter(HDim, SDim, init=uniform)
```
Here the Bias matrix will be zero initialized, and the weight matrix will be initialized with uniform random numbers. Please consult the [NDL Functions Reference] to find which functions accept optional parameters.

## Tagging special values

As an alternate to providing an array of special nodes that are used as features, labels, criteria, etc, optional parameters can be used. So instead of using:
```
FeatureNodes=(features)
LabelNodes=(labels)
CriteriaNodes=(CrossEntropy)
EvalNodes=(ErrPredict)
OutputNodes=(Plus2)
```
the same network can be defined as
```
# constants defined
# Sample, Hidden, and Label dimensions
SDim=784
HDim=256
LDim=10

features=Input(SDim, tag=feature)
labels=Input(LDim, tag=label)

# Layer operations
L1 = RBFF(features, HDim, SDim)
L2 = RBFF(L1, HDim, HDim)
L3 = RBFF(L2, HDim, HDim)
CE = SMBFF(L3, LDim, HDim, labels, tag=Criteria)
Err=ErrorPrediction(labels, CE.F, tag=Eval)

# rootNodes defined here
OutputNodes=(CE.F)
```
This approach avoids adding elements to the node arrays. Instead it sets the ```tag``` optional parameter on the functions or macros that return the value that fits into the specified category. In this case, since the output node is actually computed inside a macro, we must specify it explicitly.


 





Many [[NDL Functions]] have optional parameters that change the behavior of the function. For example:
```
B0=Parameter(HDim, init=zero)
```
