This section provides information on BrainScript built-in functions.

The declarations of all built-in functions can be found in the [`CNTK.core.bs`](https://github.com/Microsoft/CNTK/tree/master/Source/CNTK/BrainScript/CNTKCoreLib) located next to the CNTK binary.

The primitive operations and layers are declared in the global namespace. Additional operations are declared in namespaces, and will be given with the respective prefix (e.g. `BS.RNN.LSTMP`).

#### Layers (note: requires latest master build, or 1.7 binaries available mid August)
 - [`DenseLayer`](./Layers-Reference#denselayer-linearlayer)` {outDim, bias= true, activation=Identity, init='uniform', initValueScale=1}`  
 - [`ConvolutionalLayer`](./Layers-Reference#convolutionallayer)` {numOutputChannels, filterShape, activation = Identity,`  
                      `init = "uniform", initValueScale = 1,`  
                      `stride = 1, pad = false, lowerPad = 0, upperPad = 0,` 
                      `bias=true,  
                      ` maxTempMemSizeInSamples = 0}`  
 - [`MaxPoolingLayer`](./Layers-Reference#maxpoolinglayer-averagepoolinglayer)` {filterShape, stride = 1, pad = false, lowerPad = 0, upperPad = 0}`  
 - [`AveragePoolingLayer`](./Layers-Reference#maxpoolinglayer-averagepoolinglayer)` {filterShape, stride = 1, pad = false, lowerPad = 0, upperPad = 0}`  
 - [`EmbeddingLayer`](./Layers-Reference#embeddinglayer)` {outDim, embeddingPath = '', transpose = false}`  
 - [`RecurrentLSTMLayer`](./Layers-Reference#recurrentlstmlayer)` {outputDim, cellShape = None, goBackwards = false, enableSelfStabilization = false}`  
 - [`DelayLayer`](./Layers-Reference#delaylayer)` {T=1, defaultHiddenActivation=0}`  
 - [`Dropout`](./Dropout)  
 - [`BatchNormalizationLayer`](./Layers-Reference#batchnormalizationlayer-layernormalizationlayer-stabilizerlayer)` {spatialRank = 0, initialScale = 1,  
                         normalizationTimeConstant = 0, blendTimeConstant = 0,  
                         epsilon = 0.00001, useCntkEngine = true}`  
 - [`LayerNormalizationLayer`](./Layers-Reference#batchnormalizationlayer-layernormalizationlayer-stabilizerlayer)` {dim = None, initScale = 1, initBias = 0}`  
 - [`StabilizerLayer`](./Layers-Reference#batchnormalizationlayer-layernormalizationlayer-stabilizerlayer)`{}`  
 - [`FeatureMVNLayer`](./Layers-Reference#featuremvnlayer)`{}`  

#### Activation functions
 - [`Sigmoid`](./Activations-Functions)`(x, tag='')`  
 - [`Tanh`](./Activations-Functions)`(x, tag='')`  
 - [`ReLU`](./Activations-Functions)`(x, tag='')`  
 - [`Softmax`](./Activations-Functions)`(x, axis=0, tag='')`  
 - [`LogSoftmax`](./Activations-Functions)`(x, tag='')`  

#### Elementwise operations, unary
 - `Abs (x, tag='')`  
 - `Ceil (x, tag='')`  
 - `Cosine (x, tag='')`  
 - `Clip (x, minValue, maxValue, tag='')`  
 - `Exp (x, tag='')`  
 - `Floor (x, tag='')`  
 - `Log (x, tag='')`  
 - `Negate (x, tag='')`  
   Note: `-x` is short for `Negate (x)`  
 - `BS.Boolean.Not (b, tag='')`  
 - `Reciprocal (x, tag='')`  
 - `Round (x, tag='')`  
 - `Sin (x, tag='')`  
 - `Sqrt (x, tag='')`  

#### Elementwise operations, binary
 - `ElementDivide (x, y, tag='')`  
 - `ElementTimes (x, y, tag='')`  
   Note: `x .* y` is short for `ElementTimes (x, y)`  
 - `Minus (x, y, tag='')`  
   Note: `x - y` is short for `Minus (x, y)`  
 - `Plus (x, y, tag='')`  
   Note: `x + y` is short for `Plus (x, y)`  
 - `LogPlus (x, y, tag='')`  

 - `BS.Boolean.And (a, b)`  
   `BS.Boolean.Or (a, b)`  
   `BS.Boolean.Xor (a, b)`  

#### Elementwise operations, ternary
 - `If (condition, thenVal, elseVal)`  

#### Matrix product and convolution
 - [`Times`](./Times-and-TransposeTimes)`(A, B, outputRank=1, tag='')`  
   Note: `A * B` is short for `Times (A, B, outputRank=1)`  
 - [`TransposeTimes`](./Times-and-TransposeTimes)`(A, B, outputRank=1, tag='')`  

 - [`Convolution`](./Convolution)`(weights, x, kernelShape, mapCount=(0), stride=(1), sharing=(true), autoPadding=(true), lowerPadding=(0), upperPadding=(0), imageLayout='CHW', maxTempMemSizeInSamples=0, tag='')`  
 - [`Pooling`](./Pooling)`(x, poolKind/*'max'|'average'*/, kernelShape, stride=(1), autoPadding=(true), lowerPadding=(0), upperPadding=(0), imageLayout='CHW', tag='')`  

#### Inputs
 - `DynamicAxis (tag='')`

 - `Input (shape, dynamicAxis='', tag='feature')`  
   `SparseInput (shape, dynamicAxis='', tag='feature')`  
   `ImageInput (imageWidth, imageHeight, imageChannels, imageLayout='CHW', dynamicAxis='', tag='feature')`  
   `SparseImageInput (imageWidth, imageHeight, imageChannels, imageLayout='CHW', dynamicAxis='', tag='feature')`  

 - `EnvironmentInput (propertyName, tag='')`  

 - `MeanVarNorm(feat) = PerDimMeanVarNormalization(feat, Mean (feat), InvStdDev (feat))`  
   `Mean (x, tag='')`, `InvStdDev (x, tag='')`  
   `PerDimMeanVarNormalization (x, mean, invStdDev, tag='')`,
   `PerDimMeanVarDeNormalization (x, mean, invStdDev, tag='')`    

#### Variables and constants
 - `ConstantTensor (scalarVal, shape, tag='')`  
   `Constant (scalarVal, rows=1, cols=1, ...) = ConstantTensor (scalarVal, (rows:cols), ...)`  
   `ConstantFromString (literal, tag='')`  

 - `ParameterTensor (dims, learningRateMultiplier=1.0, init='uniform'/*|fixedValue|gaussian|fromFile*/, initValueScale=1.0, value=0.0, initFromFilePath='', initFromLiteral='', initOnCPUOnly=true, randomSeed=-1, tag='')`  
   `Parameter (outputDim, inputDim, ...) = ParameterTensor ((outputDim:input), ...)`  
   `WeightParam (outputDim, inputDim) = Parameter (outputDim, inputDim, init='uniform', initValueScale=1, initOnCPUOnly=true, randomSeed=1)`  
   `DiagWeightParam (outputDim)       = ParameterTensor ((outputDim), init='uniform', initValueScale=1, initOnCPUOnly=true, randomSeed=1)`  
   `BiasParam (dim)                   = ParameterTensor ((dim), init='fixedValue', value=0.0)`  
   `ScalarParam()                     = BiasParam (1)`  

 - `BS.Constants.Zero`, `BS.Constants.One`  
   `BS.Constants.True`, `BS.Constants.False`, `BS.Constants.None`  
 - `BS.Constants.OnesTensor (shape)`  
 - `BS.Constants.ZeroSequenceLike (x)`

#### Reductions
 - `ReduceSum (z, axis=0, tag='')`  
   `ReduceLogSum (z, tag='')`  

 - `Hardmax (z, tag='')`  
 - `CosDistance (x, y, tag='')`  

 - `SumElements (z, tag='')`  

#### Recurrence
 - `BS.Loop.Previous (x, timeStep=1, defaultHiddenActivation=0, tag='')`  
   `PastValue (shape, x, defaultHiddenActivation=0.1, ...) = BS.Loop.Previous (0, shape, ...)`  
 - `BS.Loop.Next (x, timeStep=1, defaultHiddenActivation=0, tag='')`  
   `FutureValue (shape, x, defaultHiddenActivation=0.1, ...) = BS.Loop.Next (0, shape, ...)`  

 - `LSTMP (outputDim, cellDim=outputDim, x, inputDim=x.shape, aux=BS.Constants.None, auxDim=aux.shape, prevState, enableSelfStabilization=false)`  

 - `ReconcileDynamicAxis (dataInput, layoutInput, tag='')`  

 - `BS.Boolean.Toggle (clk, initialValue=BS.Constants.False)`

#### Training operations
 - [`BatchNormalization (input, scale, bias, runMean, runInvStdDev, spatial, normalizationTimeConstant = 0, blendTimeConstant = 0, epsilon = 0.00001, useCntkEngine = true, imageLayout='CHW', tag='')`](./BatchNormalization)  

 - `CosDistanceWithNegativeSamples (x, y, numShifts, numNegSamples, tag='')`  

 - `Dropout (x, tag='')`  

 - `Stabilize (x, enabled=true)`  
   `StabilizeElements (x, inputDim=x.dim, enabled=true)`  

#### Criterion operations
 - `CrossEntropyWithSoftmax (targetDistribution, nonNormalizedLogClassPosteriors, tag='')`  
   `CrossEntropy (targetDistribution, classPosteriors, tag='')`  
 - `ErrorPrediction (labels, nonNormalizedLogClassPosteriors, tag='')`  
 - `MatrixL1Reg(matrix, tag='')`  
 - `MatrixL2Reg(matrix, tag='')`  
 - `SquareError (x, y, tag='')`  
 - `Logistic(label, probability, tag='')`  
   `WeightedLogistic(label, probability, instanceWeight, tag='')`  


#### Reshaping operations
 - `CNTK2.Reshape (x, shape, beginAxis=0, endAxis=0, tag='')`  
   `ReshapeDimension (x, axis, shape) = CNTK2.Reshape (x, shape, beginAxis=axis, endAxis=axis + 1) `  
   `FlattenDimensions (x, axis, num) = CNTK2.Reshape (x, 0, beginAxis=axis, endAxis=axis + num)`  
   `SplitDimension (x, axis, N) = ReshapeDimension (x, axis, 0:N)`  

 - `Slice (beginIndex, endIndex, input, axis=1, tag='')`  
   `BS.Sequences.First (x) = Slice (0,  1, x,  axis=-1)`  
   `BS.Sequences.Last (x)  = Slice (-1, 0, x,  axis=-1)`  

 - `Splice (inputs, axis=1)`  

 - `TransposeDimensions (x, axis1, axis2, tag='')`  
   `Transpose (x) = TransposeDimensions (x, 1, 2)`  

 - `BS.Sequences.BroadcastSequenceAs (type, data1)`  

 - [`BS.Sequences.Gather (where, x)`](BS.Sequences.Gather)  
   `BS.Sequences.Scatter (where, y)`  
   `Where (cond, tag='')`  
   `IsFirst (x)`  
   `IsLast (x)`  

#### Recurrence
 - `BS.RNNs.RecurrentLSTMP (outputDim, cellDim=outputDim, x, inputDim=x.shape, previousHook=BS.RNNs.PreviousHC, augmentInputHook=NoAuxInputHook, augmentInputDim=0, layerIndex=0, enableSelfStabilization=false)`  

 - `BS.RNNs.RecurrentLSTMPStack (layerShapes, cellDims=layerShapes, input, inputShape=input.shape, previousHook=PreviousHC, augmentInputHook=NoAuxInputHook, augmentInputShape=0, enableSelfStabilization=false)`  
 - `BS.RNNs.RecurrentBirectionalLSTMPStack (layerShapes, cellDims=layerShapes, input, inputShape=input.dim, previousHook=PreviousHC, nextHook=NextHC, enableSelfStabilization=false)`  

#### Sequence-to-sequence support
 - `BS.Seq2Seq.CreateAugmentWithFixedWindowAttentionHook (attentionDim, attentionSpan, decoderDynamicAxis, encoderOutput, enableSelfStabilization=false)`  
 - `BS.Seq2Seq.GreedySequenceDecoderFrom (modelAsTrained)`  
 - `BS.Seq2Seq.BeamSearchSequenceDecoderFrom (modelAsTrained, beamDepth)`  

#### Special-purpose operations
 - `ClassBasedCrossEntropyWithSoftmax (labelClassDescriptorVectorSequence, mainInputInfo, mainWeight, classLogProbsBeforeSoftmax, tag='')`  

#### Model editing
 - `BS.Network.Load (pathName)`  
 - `BS.Network.Edit (inputModel, editFunctions, additionalRoots)`  
 - [`BS.Network.CloneFunction (inputNodes, outputNodes, parameters="learnable" /*|"constant"|"shared"*/)`](./CloneFunction)

#### Other
 - `Fail (what)`  
 - `IsSameObject (a, b)`  
 - `Trace (node, say='', logFrequency=traceFrequency, logFirst=10, logGradientToo=false, onlyUpToRow=100000000, onlyUpToT=100000000, format=[], tag='')`

#### Deprecated
 - `ColumnElementTimes (...) = ElementTimes (...)`  
 - `DiagTimes (...) = ElementTimes (...)`  
 - `LearnableParameter(...) = Parameter(...)`  
 - `LookupTable (embeddingMatrix, inputTensor)`  
 - `RowRepeat (input, numRepeats, tag='')`  
 - `RowSlice (beginIndex, numRows, input, tag='') = Slice(beginIndex, beginIndex + numRows, input, axis = 1)`  
 - `RowStack (inputs, tag='')`  
 - `RowElementTimes (...) = ElementTimes (...)`  
 - `Scale (...) = ElementTimes (...)`  
