This section provides information on BrainScript built-in functions implemented by today.

The declarations of all functions can be found in the `CNTK.core.bs` located next to the CNTK binary.

The primitive operations are declared in the global namespace. Additional operations are declared in namespaces.

### Overview

#### Inputs
 - [`Input (shape, dynamicAxis='', tag='feature')`](#Input)  
 - [`SparseInput (shape, dynamicAxis='', tag='feature')`](#Input)  
 - [`ImageInput (imageWidth, imageHeight, imageChannels, imageLayout='CHW', dynamicAxis='', tag='feature')`](#Input)  
 - [`SparseImageInput (imageWidth, imageHeight, imageChannels, imageLayout='CHW', dynamicAxis='', tag='feature')`](#Input)  

 - [`DynamicAxis (tag='')`](#dynamicaxis)

 - [`EnvironmentInput (propertyName, tag='')`](#EnvironmentInput)  

#### Variables and constants
 - [`ParameterTensor(dims, learningRateMultiplier=1.0, init='uniform'/*|fixedValue|gaussian|fromFile*/, initValueScale=1.0, value=0.0, initFromFilePath='', initFromLiteral='', initOnCPUOnly=true, randomSeed=-1, tag='')`](#parametertensor)  
   `Parameter (outputDim, inputDim, ...) = ParameterTensor ((outputDim:input), ...)`  
 - [`ConstantTensor (scalarVal, shape, tag='')`](#)  
   `Constant (scalarVal, rows=1, cols=1, ...) = ConstantTensor (scalarVal, (rows:cols), ...)`  
 - [`ConstantFromString (literal, tag='')`](#)  


 - `BS.Constants.Zero`, `BS.Constants.One`  
 - `BS.Constants.True`, `BS.Constants.False`, `BS.Constants.None`  
 - `BS.Constants.OnesTensor (shape)`  
 - `BS.Constants.ZeroSequenceLike (x)`

#### Predefined layers
 - [`BS.RNNs.RecurrentLSTMP (outputDim, cellDim=outputDim, x, inputDim=x.dim, previousHook=BS.RNNs.PreviousHC, augmentInputHook=NoAuxInputHook, augmentInputDim=0, layerIndex=0, enableSelfStabilization=false)`](#RecurrentLSTMP)  

#### Predefined stacks of layers
 - [`BS.RNNs.RecurrentLSTMPStack (layerShapes, cellDims=layerShapes, input, inputShape=input.shape, previousHook=PreviousHC, augmentInputHook=NoAuxInputHook, augmentInputShape=0, enableSelfStabilization=false)`](#RecurrentLSTMPStack)  
 - [`BS.RNNs.RecurrentBirectionalLSTMPStack (layerShapes, cellDims=layerShapes, input, inputShape=input.dim, previousHook=PreviousHC, nextHook=NextHC, enableSelfStabilization=false)`](#RecurrentBirectionalLSTMPStack)  

#### Matrix product and convolution
 - [`Times(A, B, outputRank=1, tag='')`](#Times)  
   `A * B = Times (A, B)`  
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
   `-x = Negate (x)`  
 - `BS.Boolean.Not (b, tag='')`  
 - `Round (x, tag='')`  
 - `Sin (x, tag='')`  
 - `Sqrt (x, tag='')`  

#### Elementwise operations, binary
 - [`ElementDivide (x, y, tag='')`](#)  
 - [`ElementTimes (x, y, tag='')`](#)  
   `x .* y = ElementTimes (x, y)`  
 - [`Minus (x, y, tag='')`](#Plus)  
   `x - y = Minus (x, y)`  
 - [`Plus (x, y, tag='')`](#Plus)  
   `x + y = Plus (x, y)`  
 - [`LogPlus (x, y, tag='')`](#Plus)  

 - [`And (a, b)`](#)  
 - [`Or (a, b)`](#)  
 - [`Xor (a, b)`](#)  

#### Elementwise operations, ternary
 - [`If (condition, thenVal, elseVal)`](#If)  

#### Reductions
 - [`ReduceSum (z, axis=0, tag='')`](#ReduceSum)  
 - [`ReduceLogSum (z, tag='')`](#ReduceSum)  

 - [`CosDistance (x, y, tag='')`](#CosDistance)  

 - [`SumElements (z, tag='')`](#SumElements)  

#### Neural-network specific non-linearities
 - `LogSoftmax (x, tag='')`  
 - `RectifiedLinear (x, tag='')`  
 - `Sigmoid (x, tag='')`  
 - `Softmax (x, axis=0, tag='')`  
 - `Tanh (x, tag='')`  

 - [`Dropout (x, tag='')`](#Dropout)  

#### Recurrence
 - [`BS.Loop.Previous (x, timeStep=1, defaultHiddenActivation=0, tag='')`](#Previous)  
   `PastValue (shape, x, defaultHiddenActivation=0.1, ...) = Previous (0, shape, ...)`  
 - [`BS.Loop.Next (x, timeStep=1, defaultHiddenActivation=0, tag='')`](#Next)  
   `FutureValue (shape, x, defaultHiddenActivation=0.1, ...) = Next (0, shape, ...)`  

#### Criterion nodes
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

 - [`Splice (inputs, axis=1)`](#Splice)  

#### Special-purpose operations

TODO:

* PerDimMeanVarNormalization
* [[BatchNormalization]]
