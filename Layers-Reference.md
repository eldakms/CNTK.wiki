# DenseLayer{}, LinearLayer{}

Factory function to create a fully-connected layer. `DenseLayer{}` takes with an optional non-linearity.

    DenseLayer {outDim, bias = true, activation=Identity, init='uniform', initValueScale=1}
    LinearLayer {outDim, bias=true, init='uniform', initValueScale=1}

### Parameters

* `outDim`: output dimension of this layer
* `bias`: if false, do not include a bias parameter
* `init`: type of initialization. Allowed are 'uniform', 'gaussian', and 'zero'.
* `initValueScale`: the variance random initialization is multiplied with this
* `activation` (`DenseLayer{}` only): pass a function here to be used as the activation function, such as `activation=ReLU`

### Return Value

A function that implements the desired fully-connected layer.
Specifically, the returned function implements this formula:

    returned function (v) = activation (W * v + b)  # DenseLayer{}
    returned function (v) = W * v + b               # LinearLayer{}

where `W` is a weight matrix of dimension `[outDim x (dimension of v)]`, `b` is the bias of dimension `[outdim]`.

#### Tensor support
If the returned function is applied to an input of a tensor rank > 1, e.g. a 2D image,
`W` will have the dimension `[outDim x (first dimension of input) x (second dimension of input) x ...]`.

On the other hand, `outDim` can be a vector that specifies tensor dimensions, for example `(10:10)`.
In that case,
`W` will have the dimension `[outDim[0] x outDim[1] x ... x (dimension of input)]`,
and `b` will have the tensor dimensions `[outDim[0] x outDim[1] x ...]`.

CNTK's matrix product will interpret these extra output or input dimensions as if they were flattened into a long vector.
For more details on this, see the documentation of [`Times()`](./Times-And-TransposeTimes)

#### Tensor support


### Example:

    h = DenseLayer {1024, activation=Sigmoid) (v)

or alternatively:

    Layer = DenseLayer {1024, activation=Sigmoid)
    h = Layer (v)
