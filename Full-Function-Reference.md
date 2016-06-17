This section provides information on BrainScript built-in functions implemented by today.

The declarations of all functions can be found in the `CNTK.core.bs` located next to the CNTK binary.

The primitive operations are declared in the global namespace. Additional operations are declared in namespaces, and will be given with the respective prefix (e.g. `BS.RNN.LSTMP`).

### Overview

#### Inputs
 - [`Input (shape, dynamicAxis='', tag='feature')`](#Input)  
 - [`SparseInput (shape, dynamicAxis='', tag='feature')`](#Input)  
 - [`ImageInput (imageWidth, imageHeight, imageChannels, imageLayout='CHW', dynamicAxis='', tag='feature')`](#Input)  
 - [`SparseImageInput (imageWidth, imageHeight, imageChannels, imageLayout='CHW', dynamicAxis='', tag='feature')`](#Input)  

 - [`DynamicAxis (tag='')`](#dynamicaxis)

 - [`EnvironmentInput (propertyName, tag='')`](#EnvironmentInput)  

 - [`MeanVarNorm(feat) = PerDimMeanVarNormalization(feat, Mean (feat), InvStdDev (feat))`](#MeanVarNorm)  
   `Mean (x, tag='')`, `InvStdDev (x, tag='')`
   `PerDimMeanVarNormalization (x, mean, invStdDev, tag='')`  
   `PerDimMeanVarDeNormalization (x, mean, invStdDev, tag='')`  

#### Variables and constants
 - [`ParameterTensor (dims, learningRateMultiplier=1.0, init='uniform'/*|fixedValue|gaussian|fromFile*/, initValueScale=1.0, value=0.0, initFromFilePath='', initFromLiteral='', initOnCPUOnly=true, randomSeed=-1, tag='')`](#parametertensor)  
   `Parameter (outputDim, inputDim, ...) = ParameterTensor ((outputDim:input), ...)`  
   `WeightParam (outputDim, inputDim) = Parameter (outputDim, inputDim, init='uniform', initValueScale=1, initOnCPUOnly=true, randomSeed=1)`  
   `DiagWeightParam (outputDim)       = ParameterTensor ((outputDim), init='uniform', initValueScale=1, initOnCPUOnly=true, randomSeed=1)`  
   `BiasParam (dim)                   = ParameterTensor ((dim), init='fixedValue', value=0.0)`  
   `ScalarParam()                     = BiasParam (1)`  

 - [`ConstantTensor (scalarVal, shape, tag='')`](#)  
   `Constant (scalarVal, rows=1, cols=1, ...) = ConstantTensor (scalarVal, (rows:cols), ...)`  
 - [`ConstantFromString (literal, tag='')`](#)  

 - `BS.Constants.Zero`, `BS.Constants.One`  
 - `BS.Constants.True`, `BS.Constants.False`, `BS.Constants.None`  
 - `BS.Constants.OnesTensor (shape)`  
 - `BS.Constants.ZeroSequenceLike (x)`

#### Predefined layers
 - [`BS.RNNs.RecurrentLSTMP (outputDim, cellDim=outputDim, x, inputDim=x.shape, previousHook=BS.RNNs.PreviousHC, augmentInputHook=NoAuxInputHook, augmentInputDim=0, layerIndex=0, enableSelfStabilization=false)`](#RecurrentLSTMP)  

 - [`Embedding (embeddingDim, x, inputDim=x.shape, initFrom='fromFile'/*|gaussian|uniform*/, embeddingPath='', sparseInput=false, learningRateWeight=0.0)`](#Embedding)

#### Predefined stacks of layers
 - [`BS.RNNs.RecurrentLSTMPStack (layerShapes, cellDims=layerShapes, input, inputShape=input.shape, previousHook=PreviousHC, augmentInputHook=NoAuxInputHook, augmentInputShape=0, enableSelfStabilization=false)`](#RecurrentLSTMPStack)  
 - [`BS.RNNs.RecurrentBirectionalLSTMPStack (layerShapes, cellDims=layerShapes, input, inputShape=input.dim, previousHook=PreviousHC, nextHook=NextHC, enableSelfStabilization=false)`](#RecurrentBirectionalLSTMPStack)  

#### Matrix product and convolution
 - [`Times(A, B, outputRank=1, tag='')`](#Times)  
   Note: `A * B` is short for `Times (A, B, outputRank=1)`  
 - [`TransposeTimes(A, B, outputRank=1, tag='')`](#Times)  

 - [`Convolution (weights, x, kernelShape, mapCount=(1), stride=(1), sharing=(true), autoPadding=(true), lowerPadding=(0), upperPadding=(0), imageLayout='CHW', maxTempMemSizeInSamples=0, tag='')`](#)  
 - [`Pooling (x, poolKind/*'max'|'average'*/, kernelShape, stride=(1), autoPadding=(true), lowerPadding=(0), upperPadding=(0), imageLayout='CHW', tag='')`](#)  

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
 - `Round (x, tag='')`  
 - `Sin (x, tag='')`  
 - `Sqrt (x, tag='')`  

#### Elementwise operations, binary
 - [`ElementDivide (x, y, tag='')`](#)  
 - [`ElementTimes (x, y, tag='')`](#)  
   Note: `x .* y` is short for `ElementTimes (x, y)`  
 - [`Minus (x, y, tag='')`](#Plus)  
   Note: `x - y` is short for `Minus (x, y)`  
 - [`Plus (x, y, tag='')`](#Plus)  
   Note: `x + y` is short for `Plus (x, y)`  
 - [`LogPlus (x, y, tag='')`](#Plus)  

 - [`BS.Boolean.And (a, b)`](#AndOrXor)  
 - [`BS.Boolean.Or (a, b)`](#AndOrXor)  
 - [`BS.Boolean.Xor (a, b)`](#AndOrXor)  

#### Elementwise operations, ternary
 - [`If (condition, thenVal, elseVal)`](#If)  

#### Reductions
 - [`ReduceSum (z, axis=0, tag='')`](#ReduceSum)  
 - [`ReduceLogSum (z, tag='')`](#ReduceSum)  

 - [`Hardmax (z, tag='')`](#Hardmax)  
 - [`CosDistance (x, y, tag='')`](#CosDistance)  

 - [`SumElements (z, tag='')`](#SumElements)  

#### Neural-network specific non-linearities
 - `LogSoftmax (x, tag='')`  
 - `RectifiedLinear (x, tag='')`  
 - `Sigmoid (x, tag='')`  
 - `Softmax (x, axis=0, tag='')`  
 - `Tanh (x, tag='')`  

#### Recurrence
 - [`BS.Loop.Previous (x, timeStep=1, defaultHiddenActivation=0, tag='')`](#Previous)  
   `PastValue (shape, x, defaultHiddenActivation=0.1, ...) = Previous (0, shape, ...)`  
 - [`BS.Loop.Next (x, timeStep=1, defaultHiddenActivation=0, tag='')`](#Next)  
   `FutureValue (shape, x, defaultHiddenActivation=0.1, ...) = Next (0, shape, ...)`  

 - `LSTMP (outputDim, cellDim=outputDim, x, inputDim=x.shape, aux=BS.Constants.None, auxDim=aux.shape, prevState, enableSelfStabilization=false)`  

 - `ReconcileDynamicAxis (dataInput, layoutInput, tag='')`  

 - `BS.Boolean.Toggle (clk, initialValue=BS.Constants.False)`

#### Training operations
 - [`BatchNormalization (input, scale, bias, runMean, runInvStdDev, spatial, normalizationTimeConstant = 0, blendTimeConstant = 0, epsilon = 0.00001, useCntkEngine = true, imageLayout='CHW', tag='')`](#BatchNormalization)

 - [`Dropout (x, tag='')`](#Dropout)  

 - [`Stabilize (x, enabled=true)`](#Stabilize)  
   `StabilizeElements (x, inputDim=x.dim, enabled=true)`  

 - `CosDistanceWithNegativeSamples (x, y, numShifts, numNegSamples, tag='')`  

#### Criterion operations
 - [`CrossEntropyWithSoftmax (targetDistribution, nonNormalizedLogClassPosteriors, tag='')`](#CrossEntropy)  
   [`CrossEntropy (targetDistribution, classPosteriors, tag='')`](#CrossEntropy)  
 - [`ErrorPrediction (labels, nonNormalizedLogClassPosteriors, tag='')`](#ErrorPrediction)  
 - [`MatrixL1Reg(matrix, tag='')`](#MatrixReg)  
 - [`MatrixL2Reg(matrix, tag='')`](#MatrixReg)  
 - [`SquareError (x, y, tag='')`](#SquareError)  

#### Reshaping operations
 - [`CNTK2.Reshape (x, shape, beginAxis=0, endAxis=0, tag='')`](#Reshape)  
   `ReshapeDimension (x, axis, shape) = CNTK2.Reshape (x, shape, beginAxis=axis, endAxis=axis + 1) `  
   `FlattenDimensions (x, axis, num) = CNTK2.Reshape (x, 0, beginAxis=axis, endAxis=axis + num)`  
   `SplitDimension (x, axis, N) = ReshapeDimension (x, axis, 0:N)`  

 - [`TransposeDimensions (x, axis1, axis2, tag='')`](#)  
   `Transpose (x) = TransposeDimensions (x, 1, 2)`  

 - [`Slice (beginIndex, endIndex, input, axis=1, tag='')`](#Slice)  
   `BS.Sequences.First (x) = Slice (0,  1, x,  axis=-1)`  
   `BS.Sequences.Last (x)  = Slice (-1, 0, x,  axis=-1)`  

 - `BS.Sequences.Gather (where, x)`  
   `BS.Sequences.Scatter (where, y)`  
   `Where (cond, tag='')`  

 - [`Splice (inputs, axis=1)`](#Splice)  

#### Sequence-to-sequence support
 - `BS.Seq2Seq.CreateAugmentWithFixedWindowAttentionHook (attentionDim, attentionSpan, decoderDynamicAxis, encoderOutput, enableSelfStabilization=false)`  
 - `BS.Seq2Seq.GreedySequenceDecoderFrom (modelAsTrained)`  
 - `BS.Seq2Seq.BeamSearchSequenceDecoderFrom (modelAsTrained, beamDepth)`  

#### Special-purpose operations
 - [`ClassBasedCrossEntropyWithSoftmax (labelClassDescriptorVectorSequence, mainInputInfo, mainWeight, classLogProbsBeforeSoftmax, tag='')`](#ClassBasedCrossEntropyWithSoftmax)  

 - `BS.Network.Load (pathName)`  
 - `BS.Network.Edit (inputModel, editFunctions, additionalRoots)`  

 - `Trace (node, say='', logFrequency=traceFrequency, logFirst=10, logGradientToo=false, onlyUpToRow=100000000, onlyUpToT=100000000, format=[], tag='')`

#### Other
 - `Fail (what)`  
 - `IsSameObject (a, b)`  
