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

    DenseLayer {outDim, activation=Identity, init='uniform', initValueScale=1, bias=true}
    LinearLayer {outDim, init='uniform', initValueScale=1, bias=true}

### Parameters

* `outDim`: output dimension of this layer
* `activation` (`DenseLayer{}` only): pass a function here to be used as the activation function, such as `activation=ReLU`
* `init` ("uniform"|"gaussian"|"zero"): type of initialization for the weights
* `initValueScale`: the variance random initialization is multiplied with this
* `bias`: if false, do not include a bias parameter

### Return Value

A function that implements the desired fully-connected layer. See description.

### Description

Use these factory functions to create a fully-connected layer.
Use `DenseLayer{}` if you would like an activation function to be included, otherwise `LinearLayer{}`.

Each these factory functions create a function object that contains a learnable weight matrix and,
unless `bias=false`, a learnable bias. The function object can be used like a function,
which implements one of these formulas:

    DenseLayer{...} (v) = activation (W * v + b)
    LinearLayer{...} (v) = W * v + b

where `W` is a weight matrix of dimension `[outDim x (dimension of v)]`, `b` is the bias of dimension `[outdim]`,
and the resulting value has dimension (or tensor dimensions) as given by `outDim`.

#### Tensor support
If the returned function is applied to an input of a tensor rank > 1, e.g. a 2D image,
`W` will have the dimension `[outDim x (first dimension of input) x (second dimension of input) x ...]`.

On the other hand, `outDim` can be a vector that specifies tensor dimensions, for example `(10:10)`.
In that case,
`W` will have the dimension `[outDim[0] x outDim[1] x ... x (dimension of input)]`,
and `b` will have the tensor dimensions `[outDim[0] x outDim[1] x ...]`.

CNTK's matrix product will interpret these extra output or input dimensions as if they were flattened into a long vector.
For more details on this, see the documentation of [`Times()`](./Times-And-TransposeTimes)

### Example:

    h = DenseLayer {1024, activation=Sigmoid) (v)

or alternatively:

    Layer = DenseLayer {1024, activation=Sigmoid)
    h = Layer (v)

# ConvolutionalLayer

Creates a convolution layer with optional non-linearity.

    ConvolutionalLayer {numOutputChannels, filterShape,
                        activation = Identity,
                        init = "uniform", initValueScale = 1,
                        stride = 1, pad = false, lowerPad = 0, upperPad = 0,
                        bias = true,
                        maxTempMemSizeInSamples = 0}

### Parameters

* `numOutputChannels`: number of output channels (number of filters)
* `filterShape`: *spatial* extent of the filter, e.g. `(5:5)` for a 2D filter. The input-channel dimension
is *not* to be included here.
* `activation`: optional non-linearity, e.g. `activation=ReLU`
* `init` ("uniform"|"gaussian"|"zero"): type of initialization for the weights
* `initValueScale`: the variance random initialization is multiplied with this
* `stride`: increment when sliding the filter over the input. E.g. `(2:2)` to reduce the dimensions by 2
* `pad`: if not set (default), then the filter will be shifted over the "valid" area of input, that is, no value outside
the area is used. If `pad` is set on the other hand, the filter will be applied to all input positions,
and values outside the valid region will be considered zero.
* `lowerPad`, `upperPad`: explicitly specify different margins for padding. Filters will
be shifted over a valid region that is (virtually) augmented with zeroes. E.g. `lowerPad=(1:2)` will append a
column of zeroes and two rows of zeroes.
The dimension of the output is extended accordingly.
* `bias`: if false, do not include a bias parameter

### Return Value

A function that implements the desired fully-connected layer. See description.

### Description

Use these factory functions to create a convolution layer.

The resulting layer applies a convolution operation on an N-dimensional tensor.
The caller specifies the spatial extend of the filter.
A set of filters of a given spatial extent (e.g. `(5:5)`) is correlated with every location of the input
(e.g. a `[640 x 480]`-sized image).
Assuming padding is enabled (`pad`) and strides are 1, this will generate an output region of the same dimension
(`[640 x 480]`).

Typically, many filters are applied at the same time. `numOutputChannels` specifies the number,
so for every input location, an entire vector of `numOutputChannels` is produced.
For our example above, setting `numOutputChannels` to 64 would in a `[640 x 480 x 64]`-sized tensor.
That last axis is called the *channel dimension*.

When convolution is applied to an input with an channel dimension,
each filter will also consist of vectors of the input's channel dimension.
E.g. when applying convolution
with a specified spatial filter extent of `(5:5)` to a `[640 x 480 x 3]`-sized color image,
each filter will be a `[5 x 5 x 3]` tensor.

All `numOutputChannels` filters stacked together is called the *kernel*.
In our example, the kernel shape will be `[5 x 5 x 3 x 64]`.

The following summarizes the relationship between the various dimensions and shapes:

    input shape    : [ (spatial dims)  x  (#input channels)                        ]
    spatial extent : [ (filterShape)                                               ]
    output shape   : [ (spatial dims)  x                     x  numOutputChannels  ]
    kernel shape   : [ (filterShape)   x  (#input channels)  x  numOutputChannels  ]

which in our example are:

    input shape    : [ 640 x 480   x   3                          ]
    spatial extent : [   5 x 5                                    ]
    output shape   : [ 640 x 480   x       x   numOutputChannels  ]
    kernel shape   : [   5 x 5     x   3   x   numOutputChannels  ]

#### Padding
If padding is not enabled, then the output region will be reduced by the boundary locations to which the full
filter extent cannot be applied. E.g. applying a `(5:5)`-extent filter to an image without padding,
the outermost 2 rows and columns of pixels would cause the filter to be applied out of bounds.
Hence, `ConvolutionalLayer{}` will reduce the dimensions accordingly.

An `[640 x 480]` image convolved with a `(5:5)` filter without padding
will leave a `[636 x 476]`-sized output region.

#### Strides
The `stride` parameters specify the increment of filters.
Stride values greater than one will lead to a sub-sampling of the output region.
E.g. filtering a `[640 x 480]` image with a stride of `(2:2)` will result in a `[320 x 240]`-sized
region with padding, and `[318 x 238]` without padding.

### Example:

    c = ConvolutionalLayer {64, (3:3), pad = true, stride = (1:1), bias=false, gaussian"} (x)

# MaxPoolingLayer, AveragePoolingLayer -- create a max- or average-pooling layer
_PoolingLayer {poolKind,            # "max" or "average"
               filterShape,         # e.g. (3:3)
               stride = 1, pad = false,
               lowerPad = 0, upperPad = 0} = # TODO: support this
{
    apply (x) = Pooling (x, poolKind, filterShape, stride = stride, autoPadding = pad, lowerPad = lowerPad, upperPad = upperPad)
}.apply
MaxPoolingLayer {filterShape, stride = 1, pad = false, lowerPad = 0, upperPad = 0} =
    _PoolingLayer {"max", filterShape, stride = stride, pad = pad, lowerPad = lowerPad, upperPad = upperPad}
AveragePoolingLayer {filterShape, stride = 1, pad = false, lowerPad = 0, upperPad = 0} =
    _PoolingLayer {"average", filterShape, stride = stride, pad = pad, lowerPad = lowerPad, upperPad = upperPad}

### Parameters

### Return Value

### Description

### Example:


# RecurrentLSTMLayer -- create an LSTM layer
RecurrentLSTMLayer {outputDim,
                    cellShape = BS.Constants.None, # if set then use a projection
                    goBackwards = false,
                    enableSelfStabilization = false} =
{
    previousHook = if goBackwards then BS.RNNs.NextHC else BS.RNNs.PreviousHC
    lstm = BS.RNNs.LSTMBlock {outputDim, cellShape = cellShape, enableSelfStabilization = enableSelfStabilization}
    apply (x) = {
        prevState = previousHook (lstmState) # recurrent memory. E.g. Previous or Next, with or without initial state, beam reordering etc.

        #auxInput = augmentInputHook(x, prevState)   # optionally augment input. Constants.None if none.

        lstmState = lstm (x, prevState)
    }.lstmState.h // that's the value we return
}.apply

### Parameters

### Return Value

### Description

### Example:


# DelayLayer -- delay input
DelayLayer {T=1, defaultHiddenActivation=0} =
{
    apply (x) =
        if      T > 0 then PastValue   (0, x, timeStep=T,  defaultHiddenActivation=defaultHiddenActivation)
        else if T < 0 then FutureValue (0, x, timeStep=-T, defaultHiddenActivation=defaultHiddenActivation)
        else x
}.apply

### Parameters

### Return Value

### Description

### Example:


# BatchNormalizationLayer -- create a batch-normalization layer
BatchNormalizationLayer {spatialRank = 0,  # reduce over these dims. E.g. 2 to reduce over (w,h) in a [W x H x C]-shaped input
                         initialScale = 1,
                         normalizationTimeConstant = 0, blendTimeConstant = 0,  # TODO: normTimeConst should be INF, not 0
                         epsilon = 0.00001, useCntkEngine = true} =
{
    #normShape = _ConcatArrays (Repeat (spatialRank, 1), 0) # spatial dims get a dimension of 1 (broadcasting, while all others are inferred from input)
    normShape = (0:1)  # TODO: Update this once we support broadcasting-style parameters.
    scale        = ParameterTensor {normShape, initValue = initialScale}
    bias         = ParameterTensor {normShape, initValue = 0}
    runMean      = ParameterTensor {normShape, initValue = 0, learningRateMultiplier = 0} # note: disable learning since these are updated differently
    runInvStdDev = ParameterTensor {normShape, initValue = 0, learningRateMultiplier = 0}
    apply (x) = BatchNormalization (x, scale, bias, runMean, runInvStdDev, spatialRank > 0, normalizationTimeConstant = normalizationTimeConstant, blendTimeConstant = blendTimeConstant, epsilon = epsilon, useCntkEngine = useCntkEngine)
}.apply

# LayerNormalizationLayer -- create a layer-normalization layer
LayerNormalizationLayer {dim = BS.Constants.None, initScale = 1, initBias = 0} = if BS.Constants.IsNone (dim) then Fail ("LayerNormalizationLayer: 'dim' parameter is currently required.") else
{
    gain = ParameterTensor{(1), initValue = initScale}
    bias = ParameterTensor{(1), initValue = initBias}

    apply (x) = {
        div = Constant (1.0 / dim)

        # normalize w.r.t. actual sample statistics
        mean = div .* ReduceSum (x)
        x0 = x - mean;
        std = Sqrt (div .* ReduceSum (x0 .* x0))
        xHat = ElementDivide (x0, std)

        # denormalize with learned parameters
        val = xHat .* gain + bias
    }.val
}.apply

# StabilizerLayer -- create a scalar stabilizer [J. Droppo, 2014 -- TODO: get the reference]
StabilizerLayer {} =
{
    # BUGBUG: Calling f(x) twice will create a second set of parameters. Needs to refactor Stabilize() for this.
    apply (x) = BS.Parameters.Stabilize (x)
}.apply

### Parameters

### Return Value

### Description

### Example:

# FeatureMVNLayer -- create a corpus-level feature-normalization layer
# This can only be applied to features. Statistics are not shared across invocations,
# which is semantically OK because the values are the same. However, it is not efficient.
FeatureMVNLayer {} = MeanVarNorm




### Parameters

### Return Value

### Description

### Example:
