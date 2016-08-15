# Sigmoid(), Tanh(), ReLU(), Softmax(), LogSoftmax()

Non-linear activation functions for neural networks.

    Sigmoid (x)
    Tanh (x)
    ReLU (x)
    Softmax (x)
    LogSoftmax (x)

### Parameters

* `x`: argument to apply the non-linearity to

### Return Value

Result of applying the non-linearity.

### Description

These are the popular activation functions of neural networks.

Note that for efficiency, when using the cross-entropy training criterion,
it is often desirable to not apply a Softmax operation at the end,
but instead pass the *input* of the Softmax to `CrossEntropyWithSoftmax()`

### Example

A simple MLP that performs a 10-way classification of 40-dimensional feature vectors:

    features = Input{40}
    h = Sigmoid (ParameterTensor{256:0} * features + ParameterTensor{256})
    z = ParameterTensor{10:0}  * h * ParameterTensor{10}   # input to Softmax
    labels = Input{10}
    ce = CrossEntropyWithSoftmax (labels, z)

