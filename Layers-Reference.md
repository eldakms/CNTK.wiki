CNTK predefines a number of common layers.
What is special about layers is that they hold learnable parameters.
Hence, layers are not functions but *function objects* that can be used like functions.
For example, this is the network description for a simple 1-hidden layer model:

    h = DenseLayer {1024, activation=ReLU} (features)
    p = DenseLayer {9000, activation=Softmax} (h)

which can then, e.g., be used for training against a cross-entropy criterion:

    ce = CrossEntropy (labels, p)

If your network is a straight concatenation of operations (many are), you can use the alternative `Sequential()`
notation:

    model = Sequential (
        DenseLayer {1024, activation=ReLU} :
        DenseLayer {9000, activation=Softmax}
    )

and invoke it like this:

    p = model (features)

#### Parameter sharing
Layers allow to share parameters across sections of a model.
Consider a DSSM model which processes two input images, say `doc` and `query`
identically, and compares the resulting hidden vectors:

    imageToVec = Sequential (
        ConvolutionalLayer {32, (5:5), pad = true, activation = ReLU,
                            init = "gaussian", initValueScale = 0.0043} :
        MaxPoolingLayer {(3:3), stride = (2:2)} :
        ConvolutionalLayer {64, (5:5), pad = true, activation = ReLU,
                            init = "gaussian", initValueScale = 1.414} :
        MaxPoolingLayer {(3:3), stride = (2:2)} :
        DenseLayer {64, activation = ReLU, init = "gaussian", initValueScale = 12} :
        LinearLayer {10, init = "gaussian", initValueScale = 1.5}
    )
    zDoc   = imageToVec (doc)
    zQuery = imageToVec (query)
    sim = CosDistance (zdoc, zQuery)

where `imageToVec` is the part of the model that converts images into flat vector.
`imageToVec` is a function object that in turn contains several function objects (e.g. three instances of
`ConvolutionalLayer{}`).
`imageToVec` is instantiated once, and this instance holds the learnable parameters of all
the included function objects. Both invocations of `model()` will share
these parameters in application, and their gradients will be the sum of both invocations.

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

    DenseLayer{...} (v) = activation (W * v + b)
    LinearLayer{...} (v) = W * v + b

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
