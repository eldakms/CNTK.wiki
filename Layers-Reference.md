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

    DenseLayer {outDim, bias=true, activation=Identity, init='uniform', initValueScale=1}
    LinearLayer {outDim, bias=true, init='uniform', initValueScale=1}

### Parameters

* `outDim`: output dimension of this layer
* `bias`: if false, do not include a bias parameter
* `init`: type of initialization. Allowed are 'uniform', 'gaussian', and 'zero'.
* `initValueScale`: the variance random initialization is multiplied with this
* `activation` (`DenseLayer{}` only): pass a function here to be used as the activation function, such as `activation=ReLU`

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

### Example:

    h = DenseLayer {1024, activation=Sigmoid) (v)

or alternatively:

    Layer = DenseLayer {1024, activation=Sigmoid)
    h = Layer (v)

====

# ConvolutionalLayer -- create a convolution layer with optional non-linearity
#             [ (shifting dims)  |  (reduction dim)  |  (output dim)  |  (sample dims) ]
#    in     : [ (shifting dims)  |  (reduction dim)  |                |  (sample dims) ]
#    kernel : [ (filter dims)    |  (reduction dim)  |  (output dim)  |                ]
#    out    : [ (shifting dims)] |                   |  (output dim)  |  (sample dims) ]
ConvolutionalLayer {numOutputChannels,   # e.g. (1) or BS.Constants.None
                    filterShape,         # e.g. (3:3)
                    bias = true,
                    activation = (x=>x),
                    init = "uniform",
                    initValueScale = 1,          # TODO: rename to initScale
                    #reductionRank = 1,          # TODO: support this
                    stride = 1, pad = false,
                    lowerPad = 0, upperPad = 0,
                    #transpose = false,          # TODO: support this
                    maxTempMemSizeInSamples = 0} =
{
    reductionRank = 1 # TODO: shall become an optional parameter
    outputChannelsShape = _AsArray (numOutputChannels)
    outputRank = Length (outputChannelsShape)
    filterRank = Length (filterShape)
    kernelShape = _ConcatArrays (filterShape, Repeat (reductionRank, 0)) # kernel := filter plus reductionDims
    #W = ParameterTensor{_ConcatArrays (                kernelShape,      outputChannelsShape), init = init, initValueScale = initValueScale}  # [ W x H x C x K ]
    W = ParameterTensor{(outputChannelsShape:0), init = init, initValueScale = initValueScale}  # old-style for backwards-compatible random initialization
    b = ParameterTensor(_ConcatArrays (Repeat (Length (filterShape), 1), outputChannelsShape), initValue = 0)                                 # [ 1 x 1 x     K ]
    sharing = true    # TODO: support this
    transpose = false # TODO: support this
    apply (x) = {
        c = Convolution (W, x, filterShape, mapDims = numOutputChannels, stride = stride, sharing = sharing, autoPadding = pad, lowerPad = lowerPad, upperPad = upperPad, transpose = transpose, maxTempMemSizeInSamples = maxTempMemSizeInSamples)
        res = activation (if bias then c + b else c)
    }.res
}.apply

### Parameters

### Return Value

### Description

### Example:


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
