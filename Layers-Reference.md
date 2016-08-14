# DenseLayer

Factory function to create a fully-connected layer with an optional non-linearity.

    DenseLayer {outDim, bias = true, activation=Identity, init='uniform', initValueScale=1}

### Parameters

* `activation`: pass a function here to be used as the activation function, such as `activation=ReLU`
* all other parameters: see [`LinearLayer{}`](#LinearLayer)

### Return Value

A function that implements the desired fully-connected layer.

### Example:

    h = DenseLayer {1024, activation=Sigmoid) (v)

or alternatively:

    Layer = DenseLayer {1024, activation=Sigmoid)
    h = Layer (v)

# LinearLayer

Factory function to create a fully-connected layer with an optional non-linearity.

    LinearLayer {outDim, bias=true, init='uniform', initValueScale=1}

### Parameters

* `outDim`: output dimension of this layer
* `bias`: if false, do not include a bias parameter
* `init`: type of initialization. Allowed are 'uniform', 'gaussian', and 'zero'.
* `initValueScale`: the variance random initialization is multiplied with this
