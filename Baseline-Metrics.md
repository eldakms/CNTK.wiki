**This page is work in progress**

Here the baseline metrics in CNTK are summarized.

* [Examples/Image/MNIST/01_OneHidden](#Examples/Image/MNIST/01_OneHidden)
* [Examples/Image/MNIST/02_Convolution](#Examples/Image/MNIST/02_Convolution)
* [Examples/Image/MNIST/03_ConvBatchNorm](#Examples/Image/MNIST/03_ConvBatchNorm)
* [Examples/Image/Miscellaneous/CIFAR-10/01_Convolution](#Examples/Image/Miscellaneous/CIFAR-10/01_Convolution)
* [Examples/Image/Miscellaneous/CIFAR-10/02_BatchNormConv](#Examples/Image/Miscellaneous/CIFAR-10/02_BatchNormConv)
* [Examples/Image/Miscellaneous/CIFAR-10/03_ResNet](#Examples/Image/Miscellaneous/CIFAR-10/03_ResNet)
* [Examples/Image/Miscellaneous/CIFAR-10/04_ResNet_56](#Examples/Image/Miscellaneous/CIFAR-10/04_ResNet_56)
* [Examples/Image/Miscellaneous/CIFAR-10/05_ConvLocal](#Examples/Image/Miscellaneous/CIFAR-10/05_ConvLocal)
* [Examples/Other/Simple2d/MultiGpu](#Examples/Other/Simple2d/MultiGpu)
* [Examples/Other/Simple2d/Simple](#Examples/Other/Simple2d/Simple)
* [Examples/Speech/AN4/FeedForward](#Examples/Speech/AN4/FeedForward)
* [Examples/Speech/AN4/LSTM](#Examples/Speech/AN4/LSTM)
* [Examples/Speech/TIMIT/AdaptLearnRate](#Examples/Speech/TIMIT/AdaptLearnRate)
* [Examples/Speech/TIMIT/CrossValidateSimpleNetwork](#Examples/Speech/TIMIT/CrossValidateSimpleNetwork)
* [Examples/Speech/TIMIT/EvalSimpleNetwork](#Examples/Speech/TIMIT/EvalSimpleNetwork)
* [Examples/Speech/TIMIT/TrainAutoEncoder](#Examples/Speech/TIMIT/TrainAutoEncoder)
* [Examples/Speech/TIMIT/TrainLstm](#Examples/Speech/TIMIT/TrainLstm)
* [Examples/Speech/TIMIT/TrainMultiInput](#Examples/Speech/TIMIT/TrainMultiInput)
* [Examples/Speech/TIMIT/TrainMultiTask](#Examples/Speech/TIMIT/TrainMultiTask)
* [Examples/Speech/TIMIT/TrainNdlNetwork](#Examples/Speech/TIMIT/TrainNdlNetwork)
* [Examples/Speech/TIMIT/TrainSimpleNetwork](#Examples/Speech/TIMIT/TrainSimpleNetwork)
* [Examples/Speech/TIMIT/TrainWithPreTrain](#Examples/Speech/TIMIT/TrainWithPreTrain)
* [Examples/Speech/TIMIT/WriteBottleneck](#Examples/Speech/TIMIT/WriteBottleneck)
* [Examples/Speech/TIMIT/WriteScaledLogLike](#Examples/Speech/TIMIT/WriteScaledLogLike)
* [Examples/Text/Miscellaneous/SLU](#Examples/Text/Miscellaneous/SLU)
* [Examples/Text/PennTreebank/RNN](#Examples/Text/PennTreebank/RNN)
* [Image/AlexNet](#Image/AlexNet)
* [Image/AlexNet/Composite](#Image/AlexNet/Composite)
* [Image/QuickE2E](#Image/QuickE2E)
* [ModelExport/Model1](#ModelExport/Model1)
* [ParallelTraining/NoQuantization/DoublePrecision](#ParallelTraining/NoQuantization/DoublePrecision)
* [ParallelTraining/NoQuantization/SinglePrecision](#ParallelTraining/NoQuantization/SinglePrecision)
* [Speech/DNN/DiscriminativePreTraining](#Speech/DNN/DiscriminativePreTraining)
* [Speech/DNN/Dropout](#Speech/DNN/Dropout)
* [Speech/DNN/Parallel1BitQuantization](#Speech/DNN/Parallel1BitQuantization)
* [Speech/DNN/ParallelBM](#Speech/DNN/ParallelBM)
* [Speech/DNN/ParallelBufferedAsyncGradientAggregation](#Speech/DNN/ParallelBufferedAsyncGradientAggregation)
* [Speech/DNN/ParallelCrossValidation](#Speech/DNN/ParallelCrossValidation)
* [Speech/DNN/ParallelNoQuantization](#Speech/DNN/ParallelNoQuantization)
* [Speech/DNN/ParallelNoQuantizationBufferedAsyncGradientAggregation](#Speech/DNN/ParallelNoQuantizationBufferedAsyncGradientAggregation)
* [Speech/DNN/PlotDNN](#Speech/DNN/PlotDNN)
* [Speech/DNN/SequenceTraining](#Speech/DNN/SequenceTraining)
* [Speech/DNN/WriteCommand](#Speech/DNN/WriteCommand)
* [Speech/ExperimentalHtkmlfReader/DNN/DiscriminativePreTraining](#Speech/ExperimentalHtkmlfReader/DNN/DiscriminativePreTraining)
* [Speech/ExperimentalHtkmlfReader/DNN/Parallel1BitQuantization](#Speech/ExperimentalHtkmlfReader/DNN/Parallel1BitQuantization)
* [Speech/ExperimentalHtkmlfReader/DNN/ParallelBufferedAsyncGradientAggregation](#Speech/ExperimentalHtkmlfReader/DNN/ParallelBufferedAsyncGradientAggregation)
* [Speech/ExperimentalHtkmlfReader/DNN/ParallelNoQuantization](#Speech/ExperimentalHtkmlfReader/DNN/ParallelNoQuantization)
* [Speech/ExperimentalHtkmlfReader/DNN/ParallelNoQuantizationBufferedAsyncGradientAggregation](#Speech/ExperimentalHtkmlfReader/DNN/ParallelNoQuantizationBufferedAsyncGradientAggregation)
* [Speech/ExperimentalHtkmlfReader/DNN/WriteCommand](#Speech/ExperimentalHtkmlfReader/DNN/WriteCommand)
* [Speech/ExperimentalHtkmlfReader/LSTM/FullUtterance](#Speech/ExperimentalHtkmlfReader/LSTM/FullUtterance)
* [Speech/ExperimentalHtkmlfReader/LSTM/Truncated](#Speech/ExperimentalHtkmlfReader/LSTM/Truncated)
* [Speech/ExperimentalHtkmlfReader/QuickE2E](#Speech/ExperimentalHtkmlfReader/QuickE2E)
* [Speech/ExperimentalHtkmlfReader/SVD](#Speech/ExperimentalHtkmlfReader/SVD)
* [Speech/ExperimentalHtkmlfReader/TIMIT/AdaptLearnRate](#Speech/ExperimentalHtkmlfReader/TIMIT/AdaptLearnRate)
* [Speech/ExperimentalHtkmlfReader/TIMIT/CrossValidateSimpleNetwork](#Speech/ExperimentalHtkmlfReader/TIMIT/CrossValidateSimpleNetwork)
* [Speech/ExperimentalHtkmlfReader/TIMIT/EvalSimpleNetwork](#Speech/ExperimentalHtkmlfReader/TIMIT/EvalSimpleNetwork)
* [Speech/ExperimentalHtkmlfReader/TIMIT/TrainAutoEncoder](#Speech/ExperimentalHtkmlfReader/TIMIT/TrainAutoEncoder)
* [Speech/ExperimentalHtkmlfReader/TIMIT/TrainLstm](#Speech/ExperimentalHtkmlfReader/TIMIT/TrainLstm)
* [Speech/ExperimentalHtkmlfReader/TIMIT/TrainMultiInput](#Speech/ExperimentalHtkmlfReader/TIMIT/TrainMultiInput)
* [Speech/ExperimentalHtkmlfReader/TIMIT/TrainMultiTask](#Speech/ExperimentalHtkmlfReader/TIMIT/TrainMultiTask)
* [Speech/ExperimentalHtkmlfReader/TIMIT/TrainNdlNetwork](#Speech/ExperimentalHtkmlfReader/TIMIT/TrainNdlNetwork)
* [Speech/ExperimentalHtkmlfReader/TIMIT/TrainSimpleNetwork](#Speech/ExperimentalHtkmlfReader/TIMIT/TrainSimpleNetwork)
* [Speech/ExperimentalHtkmlfReader/TIMIT/TrainWithPreTrain](#Speech/ExperimentalHtkmlfReader/TIMIT/TrainWithPreTrain)
* [Speech/ExperimentalHtkmlfReader/TIMIT/WriteBottleneck](#Speech/ExperimentalHtkmlfReader/TIMIT/WriteBottleneck)
* [Speech/ExperimentalHtkmlfReader/TIMIT/WriteScaledLogLike](#Speech/ExperimentalHtkmlfReader/TIMIT/WriteScaledLogLike)
* [Speech/LSTM/FullUtterance](#Speech/LSTM/FullUtterance)
* [Speech/LSTM/Truncated](#Speech/LSTM/Truncated)
* [Speech/LSTM/Truncated-Kaldi](#Speech/LSTM/Truncated-Kaldi)
* [Speech/QuickE2E](#Speech/QuickE2E)
* [Speech/SVD](#Speech/SVD)
* [Speech/Simple](#Speech/Simple)
* [Text/SLU](#Text/SLU)
* [Text/SequenceClassification](#Text/SequenceClassification)
* [Text/SparseDSSM](#Text/SparseDSSM)

**Example:** <a name="Examples/Image/MNIST/01_OneHidden"></a>Examples/Image/MNIST/01_OneHidden  
**Git Hash:** 35fadc316f045d843bbd9b85061250a959268787  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.txt](../blob/master/Tests/EndToEndTests/Examples/Image/MNIST/01_OneHidden/baseline.windows.txt)|windows--|Finished Epoch[ 3 of 3]: [Training] ce = 0.27493141 * 60000 errTop1 = 0.07983333 * 60000 err = 0.07983333 * 60000 totalSamplesSeen = 180000 learningRatePerSample = 0.003125 epochTime=2.34147|Final Results: Minibatch[1-625]: errTop1 = 0.07460000 * 10000 err = 0.07460000 * 10000 ce = 0.26425332 * 10000 perplexity = 1.3024580|
|[baseline.linux.txt](../blob/master/Tests/EndToEndTests/Examples/Image/MNIST/01_OneHidden/baseline.linux.txt)|linux--|Finished Epoch[ 3 of 3]: [Training] ce = 0.27476087 * 60000 errTop1 = 0.08011667 * 60000 err = 0.08011667 * 60000 totalSamplesSeen = 180000 learningRatePerSample = 0.003125 epochTime=1.07334|Final Results: Minibatch[1-625]: errTop1 = 0.07140000 * 10000 err = 0.07140000 * 10000 ce = 0.25287636 * 10000 perplexity = 1.2877240|

**Example:** <a name="Examples/Image/MNIST/02_Convolution"></a>Examples/Image/MNIST/02_Convolution  
**Git Hash:** 35fadc316f045d843bbd9b85061250a959268787  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.txt](../blob/master/Tests/EndToEndTests/Examples/Image/MNIST/02_Convolution/baseline.windows.txt)|windows--|Finished Epoch[ 3 of 3]: [Training] ce = 0.04463579 * 60000 err = 0.01335000 * 60000 totalSamplesSeen = 180000 learningRatePerSample = 0.003125 epochTime=6.25721|Final Results: Minibatch[1-625]: err = 0.01520000 * 10000 ce = 0.04488435 * 10000 perplexity = 1.0459068|
|[baseline.linux.txt](../blob/master/Tests/EndToEndTests/Examples/Image/MNIST/02_Convolution/baseline.linux.txt)|linux--|Finished Epoch[ 3 of 3]: [Training] ce = 0.04529028 * 60000 err = 0.01366667 * 60000 totalSamplesSeen = 180000 learningRatePerSample = 0.003125 epochTime=3.73418|Final Results: Minibatch[1-625]: err = 0.01460000 * 10000 ce = 0.04549626 * 10000 perplexity = 1.0465470|
**Example:** <a name="Examples/Image/MNIST/03_ConvBatchNorm"></a>Examples/Image/MNIST/03_ConvBatchNorm  
**Git Hash:** 35fadc316f045d843bbd9b85061250a959268787  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.txt](../blob/master/Tests/EndToEndTests/Examples/Image/MNIST/03_ConvBatchNorm/baseline.windows.txt)|windows--|Finished Epoch[ 3 of 3]: [Training] ce = 0.01415997 * 60000 err = 0.00391667 * 60000 totalSamplesSeen = 180000 learningRatePerSample = 0.003125 epochTime=6.75556|Final Results: Minibatch[1-313]: err = 0.00710000 * 10000 ce = 0.02063067 * 10000 perplexity = 1.0208449|
|[baseline.linux.txt](../blob/master/Tests/EndToEndTests/Examples/Image/MNIST/03_ConvBatchNorm/baseline.linux.txt)|linux--|Finished Epoch[ 3 of 3]: [Training] ce = 0.01382984 * 60000 err = 0.00401667 * 60000 totalSamplesSeen = 180000 learningRatePerSample = 0.003125 epochTime=3.9054|Final Results: Minibatch[1-313]: err = 0.00660000 * 10000 ce = 0.02083102 * 10000 perplexity = 1.0210495|
**Example:** <a name="Examples/Image/Miscellaneous/CIFAR-10/01_Convolution"></a>Examples/Image/Miscellaneous/CIFAR-10/01_Convolution  
**Git Hash:** 35fadc316f045d843bbd9b85061250a959268787  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.txt](../blob/master/Tests/EndToEndTests/Examples/Image/Miscellaneous/CIFAR-10/01_Convolution/baseline.windows.txt)|windows--|Finished Epoch[10 of 10]: [Training] CE = 2.31216217 * 100 Err = 0.92000000 * 100 totalSamplesSeen = 1000 learningRatePerSample = 0.00015625 epochTime=0.026148|Final Results: Minibatch[1-625]: Err = 0.84020000 * 10000 CE = 2.27465317 * 10000 perplexity = 9.7245456|
|[baseline.linux.txt](../blob/master/Tests/EndToEndTests/Examples/Image/Miscellaneous/CIFAR-10/01_Convolution/baseline.linux.txt)|linux--|Finished Epoch[10 of 10]: [Training] CE = 2.29764435 * 100 Err = 0.87000000 * 100 totalSamplesSeen = 1000 learningRatePerSample = 0.00015625 epochTime=0.012689|Final Results: Minibatch[1-625]: Err = 0.86430000 * 10000 CE = 2.28476029 * 10000 perplexity = 9.8233311|
**Example:** <a name="Examples/Image/Miscellaneous/CIFAR-10/02_BatchNormConv"></a>Examples/Image/Miscellaneous/CIFAR-10/02_BatchNormConv  
**Git Hash:** 35fadc316f045d843bbd9b85061250a959268787  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.txt](../blob/master/Tests/EndToEndTests/Examples/Image/Miscellaneous/CIFAR-10/02_BatchNormConv/baseline.windows.txt)|windows--|Finished Epoch[ 5 of 5]: [Training] CE = 2.12939789 * 100 Err = 0.71000000 * 100 totalSamplesSeen = 500 learningRatePerSample = 0.00046874999 epochTime=0.02018|Final Results: Minibatch[1-625]: Err = 0.84580000 * 10000 CE = 2.27296712 * 10000 perplexity = 9.7081633|
|[baseline.linux.txt](../blob/master/Tests/EndToEndTests/Examples/Image/Miscellaneous/CIFAR-10/02_BatchNormConv/baseline.linux.txt)|linux--|Finished Epoch[ 5 of 5]: [Training] CE = 2.16844864 * 100 Err = 0.79000000 * 100 totalSamplesSeen = 500 learningRatePerSample = 0.00046874999 epochTime=0.01142|Final Results: Minibatch[1-625]: Err = 0.86810000 * 10000 CE = 2.32970283 * 10000 perplexity = 10.2748876|
**Example:** <a name="Examples/Image/Miscellaneous/CIFAR-10/03_ResNet"></a>Examples/Image/Miscellaneous/CIFAR-10/03_ResNet  
**Git Hash:** 571b092d60e131fd529081a5ed52af2dc815dc82  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.txt](../blob/master/Tests/EndToEndTests/Examples/Image/Miscellaneous/CIFAR-10/03_ResNet/baseline.windows.txt)|windows--|Finished Epoch[ 1 of 1]: [Training] CE = 2.57132506 * 128 Err = 0.92968750 * 128 totalSamplesSeen = 128 learningRatePerSample = 0.0625 epochTime=5.89365|Final Results: Minibatch[1-625]: Err = 0.90000000 * 10000 CE = 2.30325554 * 10000 perplexity = 10.0067067|
|[baseline.linux.gpu.txt](../blob/master/Tests/EndToEndTests/Examples/Image/Miscellaneous/CIFAR-10/03_ResNet/baseline.linux.gpu.txt)|linux-gpu-|Finished Epoch[ 1 of 1]: [Training] CE = 2.59398246 * 128 Err = 0.96093750 * 128 totalSamplesSeen = 128 learningRatePerSample = 0.0625 epochTime=2.51807|Final Results: Minibatch[1-625]: Err = 0.90000000 * 10000 CE = 2.30336944 * 10000 perplexity = 10.0078465|
**Example:** <a name="Examples/Image/Miscellaneous/CIFAR-10/04_ResNet_56"></a>Examples/Image/Miscellaneous/CIFAR-10/04_ResNet_56  
**Git Hash:** 571b092d60e131fd529081a5ed52af2dc815dc82  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.txt](../blob/master/Tests/EndToEndTests/Examples/Image/Miscellaneous/CIFAR-10/04_ResNet_56/baseline.windows.txt)|windows--|Finished Epoch[ 1 of 1]: [Training] CE = 2.58367419 * 128 Err = 0.88281250 * 128 totalSamplesSeen = 128 learningRatePerSample = 0.0062500001 epochTime=9.52717|Final Results: Minibatch[1-625]: Err = 0.90000000 * 10000 CE = 2.30259599 * 10000 perplexity = 10.0001089|
|[baseline.linux.gpu.txt](../blob/master/Tests/EndToEndTests/Examples/Image/Miscellaneous/CIFAR-10/04_ResNet_56/baseline.linux.gpu.txt)|linux-gpu-|Finished Epoch[ 1 of 1]: [Training] CE = 2.53698325 * 128 Err = 0.93750000 * 128 totalSamplesSeen = 128 learningRatePerSample = 0.0062500001 epochTime=3.69731|Final Results: Minibatch[1-625]: Err = 0.90000000 * 10000 CE = 2.30259502 * 10000 perplexity = 10.0000992|
**Example:** <a name="Examples/Image/Miscellaneous/CIFAR-10/05_ConvLocal"></a>Examples/Image/Miscellaneous/CIFAR-10/05_ConvLocal  
**Git Hash:** 35fadc316f045d843bbd9b85061250a959268787  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.txt](../blob/master/Tests/EndToEndTests/Examples/Image/Miscellaneous/CIFAR-10/05_ConvLocal/baseline.windows.txt)|windows--|Finished Epoch[ 5 of 5]: [Training] CE = 2.30257889 * 100 Err = 0.93000000 * 100 totalSamplesSeen = 500 learningRatePerSample = 0.00015625 epochTime=0.799938|Final Results: Minibatch[1-625]: Err = 0.85850000 * 10000 CE = 2.30251652 * 10000 perplexity = 9.9993143|
|[baseline.linux.txt](../blob/master/Tests/EndToEndTests/Examples/Image/Miscellaneous/CIFAR-10/05_ConvLocal/baseline.linux.txt)|linux--|Finished Epoch[ 5 of 5]: [Training] CE = 2.30259888 * 100 Err = 0.92000000 * 100 totalSamplesSeen = 500 learningRatePerSample = 0.00015625 epochTime=0.186221|Final Results: Minibatch[1-625]: Err = 0.84650000 * 10000 CE = 2.30252428 * 10000 perplexity = 9.9993918|
**Example:** <a name="Examples/Other/Simple2d/MultiGpu"></a>Examples/Other/Simple2d/MultiGpu  
**Git Hash:** e80dab7d66009531806ce70b4842146e0da00516  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.cpu.txt](../blob/master/Tests/EndToEndTests/Examples/Other/Simple2d/MultiGpu/baseline.windows.cpu.txt)|windows-cpu-|Finished Epoch[ 3 of 3]: [Training] CrossEntropyWithSoftmax = 0.15787325 * 10000 EvalErrorPrediction = 0.07430000 * 10000 totalSamplesSeen = 30000 learningRatePerSample = 0.0080000004 epochTime=0.972052|Final Results: Minibatch[1-1]: EvalErrorPrediction = 0.05306799 * 603 CrossEntropyWithSoftmax = 0.11782631 * 603 perplexity = 1.1250486|
|[baseline.windows.gpu.txt](../blob/master/Tests/EndToEndTests/Examples/Other/Simple2d/MultiGpu/baseline.windows.gpu.txt)|windows-gpu-|Finished Epoch[ 3 of 3]: [Training] CrossEntropyWithSoftmax = 0.15791792 * 10000 EvalErrorPrediction = 0.07460000 * 10000 totalSamplesSeen = 30000 learningRatePerSample = 0.0080000004 epochTime=0.970059|Final Results: Minibatch[1-1]: EvalErrorPrediction = 0.05638474 * 603 CrossEntropyWithSoftmax = 0.12022919 * 603 perplexity = 1.1277552|
|[baseline.linux.cpu.txt](../blob/master/Tests/EndToEndTests/Examples/Other/Simple2d/MultiGpu/baseline.linux.cpu.txt)|linux-cpu-|Finished Epoch[ 3 of 3]: [Training] CrossEntropyWithSoftmax = 0.16073358 * 10000 EvalErrorPrediction = 0.07780000 * 10000 totalSamplesSeen = 30000 learningRatePerSample = 0.0080000004 epochTime=3.65495|Final Results: Minibatch[1-1]: EvalErrorPrediction = 0.05804312 * 603 CrossEntropyWithSoftmax = 0.12790061 * 603 perplexity = 1.1364400|
|[baseline.linux.gpu.txt](../blob/master/Tests/EndToEndTests/Examples/Other/Simple2d/MultiGpu/baseline.linux.gpu.txt)|linux-gpu-|Finished Epoch[ 3 of 3]: [Training] CrossEntropyWithSoftmax = 0.16083773 * 10000 EvalErrorPrediction = 0.07760000 * 10000 totalSamplesSeen = 30000 learningRatePerSample = 0.0080000004 epochTime=0.307973|Final Results: Minibatch[1-1]: EvalErrorPrediction = 0.05804312 * 603 CrossEntropyWithSoftmax = 0.12736577 * 603 perplexity = 1.1358324|
**Example:** <a name="Examples/Other/Simple2d/Simple"></a>Examples/Other/Simple2d/Simple  
**Git Hash:** e80dab7d66009531806ce70b4842146e0da00516  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.cpu.txt](../blob/master/Tests/EndToEndTests/Examples/Other/Simple2d/Simple/baseline.windows.cpu.txt)|windows-cpu-|Finished Epoch[ 3 of 3]: [Training] CrossEntropyWithSoftmax = 0.15794755 * 10000 EvalErrorPrediction = 0.07480000 * 10000 totalSamplesSeen = 30000 learningRatePerSample = 0.0080000004 epochTime=0.871499|Final Results: Minibatch[1-1]: EvalErrorPrediction = 0.05638474 * 603 CrossEntropyWithSoftmax = 0.12474995 * 603 perplexity = 1.1328651|
|[baseline.windows.gpu.txt](../blob/master/Tests/EndToEndTests/Examples/Other/Simple2d/Simple/baseline.windows.gpu.txt)|windows-gpu-|Finished Epoch[ 3 of 3]: [Training] CrossEntropyWithSoftmax = 0.15806136 * 10000 EvalErrorPrediction = 0.07470000 * 10000 totalSamplesSeen = 30000 learningRatePerSample = 0.0080000004 epochTime=0.511151|Final Results: Minibatch[1-1]: EvalErrorPrediction = 0.05638474 * 603 CrossEntropyWithSoftmax = 0.12740351 * 603 perplexity = 1.1358752|
|[baseline.linux.cpu.txt](../blob/master/Tests/EndToEndTests/Examples/Other/Simple2d/Simple/baseline.linux.cpu.txt)|linux-cpu-|Finished Epoch[ 3 of 3]: [Training] CrossEntropyWithSoftmax = 0.15964808 * 10000 EvalErrorPrediction = 0.07750000 * 10000 totalSamplesSeen = 30000 learningRatePerSample = 0.0080000004 epochTime=2.49695|Final Results: Minibatch[1-1]: EvalErrorPrediction = 0.05970149 * 603 CrossEntropyWithSoftmax = 0.13085309 * 603 perplexity = 1.1398003|
|[baseline.linux.gpu.txt](../blob/master/Tests/EndToEndTests/Examples/Other/Simple2d/Simple/baseline.linux.gpu.txt)|linux-gpu-|Finished Epoch[ 3 of 3]: [Training] CrossEntropyWithSoftmax = 0.15971016 * 10000 EvalErrorPrediction = 0.07740000 * 10000 totalSamplesSeen = 30000 learningRatePerSample = 0.0080000004 epochTime=0.184406|Final Results: Minibatch[1-1]: EvalErrorPrediction = 0.05970149 * 603 CrossEntropyWithSoftmax = 0.13093129 * 603 perplexity = 1.1398894|
**Example:** <a name="Examples/Speech/AN4/FeedForward"></a>Examples/Speech/AN4/FeedForward  
**Git Hash:** af96f7cce6c3c78a4f1e9315e061291c79360e12  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.release.cpu.txt](../blob/master/Tests/EndToEndTests/Examples/Speech/AN4/FeedForward/baseline.windows.release.cpu.txt)|windows-cpu-release|Finished Epoch[ 1 of 1]: [Training] CrossEntropyWithSoftmax = 4.48531419 * 2048 EvalErrorPrediction = 0.90722656 * 2048 totalSamplesSeen = 2048 learningRatePerSample = 0.00390625 epochTime=0.288909||
|[baseline.windows.release.gpu.txt](../blob/master/Tests/EndToEndTests/Examples/Speech/AN4/FeedForward/baseline.windows.release.gpu.txt)|windows-gpu-release|Finished Epoch[ 1 of 1]: [Training] CrossEntropyWithSoftmax = 4.42832291 * 2048 EvalErrorPrediction = 0.91357422 * 2048 totalSamplesSeen = 2048 learningRatePerSample = 0.00390625 epochTime=0.052947||
**Example:** <a name="Examples/Speech/AN4/LSTM"></a>Examples/Speech/AN4/LSTM  
**Git Hash:** af96f7cce6c3c78a4f1e9315e061291c79360e12  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.release.cpu.txt](../blob/master/Tests/EndToEndTests/Examples/Speech/AN4/LSTM/baseline.windows.release.cpu.txt)|windows-cpu-release|Finished Epoch[ 1 of 1]: [Training] ce = 4.87092333 * 308 err = 0.89610390 * 308 totalSamplesSeen = 308 learningRatePerSample = 0.001953125 epochTime=8.21761||
|[baseline.windows.release.gpu.txt](../blob/master/Tests/EndToEndTests/Examples/Speech/AN4/LSTM/baseline.windows.release.gpu.txt)|windows-gpu-release|Finished Epoch[ 1 of 1]: [Training] ce = 4.86787751 * 308 err = 0.90909091 * 308 totalSamplesSeen = 308 learningRatePerSample = 0.001953125 epochTime=1.67138||
**Example:** <a name="Examples/Speech/TIMIT/AdaptLearnRate"></a>Examples/Speech/TIMIT/AdaptLearnRate  
**Git Hash:** 163a49b07f300a0a2c74b074373431af0fc6959a  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.txt](../blob/master/Tests/EndToEndTests/Examples/Speech/TIMIT/AdaptLearnRate/baseline.windows.txt)|windows--|Finished Epoch[25 of 25]: [Training] CrossEntropyWithSoftmax = 0.89024507 * 1124823 EvalErrorPrediction = 0.28983049 * 1124823 totalSamplesSeen = 28120575 learningRatePerSample = 9.5367432e-007 epochTime=19.3657|Final Results: Minibatch[1-957]: CrossEntropyWithSoftmax = 1.23338462 * 122487 perplexity = 3.43282873 EvalErrorPrediction = 0.38753500 * 12248|
|[baseline.linux.txt](../blob/master/Tests/EndToEndTests/Examples/Speech/TIMIT/AdaptLearnRate/baseline.linux.txt)|linux--|Finished Epoch[22 of 25]: [Training] CrossEntropyWithSoftmax = 0.90656258 * 1124823 EvalErrorPrediction = 0.29544648 * 1124823 totalSamplesSeen = 24746106 learningRatePerSample = 1.8626451e-09 epochTime=13.4162|Final Results: Minibatch[1-957]: CrossEntropyWithSoftmax = 1.23369242 * 122487 perplexity = 3.43388551 EvalErrorPrediction = 0.38785340 * 12248|
**Example:** <a name="Examples/Speech/TIMIT/CrossValidateSimpleNetwork"></a>Examples/Speech/TIMIT/CrossValidateSimpleNetwork  
**Git Hash:** af96f7cce6c3c78a4f1e9315e061291c79360e12  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.txt](../blob/master/Tests/EndToEndTests/Examples/Speech/TIMIT/CrossValidateSimpleNetwork/baseline.windows.txt)|windows--|Finished Epoch[25 of 25]: [Training] CrossEntropyWithSoftmax = 0.91771572 * 1124823 EvalErrorPrediction = 0.29838917 * 1124823 totalSamplesSeen = 28120575 learningRatePerSample = 7.8124998e-005 epochTime=6.70059|Final Results: Minibatch[1-3]: EvalErrorPrediction = 0.38708598 * 122487 CrossEntropyWithSoftmax = 1.23424823 * 122487 perplexity = 3.4357946|
|[baseline.linux.txt](../blob/master/Tests/EndToEndTests/Examples/Speech/TIMIT/CrossValidateSimpleNetwork/baseline.linux.txt)|linux--|Finished Epoch[25 of 25]: [Training] CrossEntropyWithSoftmax = 0.91869993 * 1124823 EvalErrorPrediction = 0.29864165 * 1124823 totalSamplesSeen = 28120575 learningRatePerSample = 7.8124998e-05 epochTime=5.74558|Final Results: Minibatch[1-3]: EvalErrorPrediction = 0.38720844 * 122487 CrossEntropyWithSoftmax = 1.23379385 * 122487 perplexity = 3.4342338|
**Example:** <a name="Examples/Speech/TIMIT/EvalSimpleNetwork"></a>Examples/Speech/TIMIT/EvalSimpleNetwork  
**Git Hash:** af96f7cce6c3c78a4f1e9315e061291c79360e12  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.txt](../blob/master/Tests/EndToEndTests/Examples/Speech/TIMIT/EvalSimpleNetwork/baseline.windows.txt)|windows--|Finished Epoch[25 of 25]: [Training] CrossEntropyWithSoftmax = 0.91771572 * 1124823 EvalErrorPrediction = 0.29838917 * 1124823 totalSamplesSeen = 28120575 learningRatePerSample = 7.8124998e-005 epochTime=6.71778|Final Results: Minibatch[1-3]: EvalErrorPrediction = 0.38678390 * 122487 CrossEntropyWithSoftmax = 1.23415428 * 122487 perplexity = 3.4354718|
|[baseline.linux.txt](../blob/master/Tests/EndToEndTests/Examples/Speech/TIMIT/EvalSimpleNetwork/baseline.linux.txt)|linux--|Finished Epoch[25 of 25]: [Training] CrossEntropyWithSoftmax = 0.91869993 * 1124823 EvalErrorPrediction = 0.29864165 * 1124823 totalSamplesSeen = 28120575 learningRatePerSample = 7.8124998e-05 epochTime=5.68802|Final Results: Minibatch[1-3]: EvalErrorPrediction = 0.38657164 * 122487 CrossEntropyWithSoftmax = 1.23369680 * 122487 perplexity = 3.4339005|
**Example:** <a name="Examples/Speech/TIMIT/TrainAutoEncoder"></a>Examples/Speech/TIMIT/TrainAutoEncoder  
**Git Hash:** af96f7cce6c3c78a4f1e9315e061291c79360e12  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.txt](../blob/master/Tests/EndToEndTests/Examples/Speech/TIMIT/TrainAutoEncoder/baseline.windows.txt)|windows--|Finished Epoch[25 of 25]: [Training] MeanSqErr.MSE = 32.12096125 * 1124823 totalSamplesSeen = 28120575 learningRatePerSample = 0.00039062501 epochTime=19.0651||
|[baseline.linux.txt](../blob/master/Tests/EndToEndTests/Examples/Speech/TIMIT/TrainAutoEncoder/baseline.linux.txt)|linux--|Finished Epoch[25 of 25]: [Training] MeanSqErr.MSE = 34.21343625 * 1124823 totalSamplesSeen = 28120575 learningRatePerSample = 0.00039062501 epochTime=11.0518||
**Example:** <a name="Examples/Speech/TIMIT/TrainLstm"></a>Examples/Speech/TIMIT/TrainLstm  
**Git Hash:** af96f7cce6c3c78a4f1e9315e061291c79360e12  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.txt](../blob/master/Tests/EndToEndTests/Examples/Speech/TIMIT/TrainLstm/baseline.windows.txt)|windows--|Finished Epoch[ 3 of 3]: [Training] cr = 1.50343554 * 1124823 Err = 0.45792805 * 1124823 totalSamplesSeen = 3374469 learningRatePerSample = 0.001 epochTime=220.201|Final Results: Minibatch[1-12249]: cr = 1.48507803 * 122487 perplexity = 4.41530993 Err = 0.45484011 * 12248|
|[baseline.linux.txt](../blob/master/Tests/EndToEndTests/Examples/Speech/TIMIT/TrainLstm/baseline.linux.txt)|linux--|Finished Epoch[ 3 of 3]: [Training] cr = 1.50376604 * 1124823 Err = 0.45738218 * 1124823 totalSamplesSeen = 3374469 learningRatePerSample = 0.001 epochTime=188.026|Final Results: Minibatch[1-12249]: cr = 1.48441294 * 122487 perplexity = 4.41237430 Err = 0.45835068 * 12248|
**Example:** <a name="Examples/Speech/TIMIT/TrainMultiInput"></a>Examples/Speech/TIMIT/TrainMultiInput  
**Git Hash:** 5d37ac5cbb3d9ded5f959cd105a0355c3bcf8dba  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.txt](../blob/master/Tests/EndToEndTests/Examples/Speech/TIMIT/TrainMultiInput/baseline.windows.txt)|windows--|Finished Epoch[25 of 25]: [Training] CE.SM = 0.90515724 * 1124823 FER = 0.29396003 * 1124823 totalSamplesSeen = 28120575 learningRatePerSample = 7.8124998e-005 epochTime=7.18345||
|[baseline.linux.txt](../blob/master/Tests/EndToEndTests/Examples/Speech/TIMIT/TrainMultiInput/baseline.linux.txt)|linux--|Finished Epoch[25 of 25]: [Training] CE.SM = 0.90594798 * 1124823 FER = 0.29372532 * 1124823 totalSamplesSeen = 28120575 learningRatePerSample = 7.8124998e-05 epochTime=6.63859||
**Example:** <a name="Examples/Speech/TIMIT/TrainMultiTask"></a>Examples/Speech/TIMIT/TrainMultiTask  
**Git Hash:** af96f7cce6c3c78a4f1e9315e061291c79360e12  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.txt](../blob/master/Tests/EndToEndTests/Examples/Speech/TIMIT/TrainMultiTask/baseline.windows.txt)|windows--|Finished Epoch[25 of 25]: [Training] ObjFcn.O = 1.19574646 * 1124823 CE1 = 1.00246428 * 1124823 FER1 = 0.32290947 * 1124823 CE2 = 1.96887777 * 1124823 FER2 = 0.78820134 * 1124823 totalSamplesSeen = 28120575 learningRatePerSample = 7.8124998e-005 epochTime=8.13539||
|[baseline.linux.txt](../blob/master/Tests/EndToEndTests/Examples/Speech/TIMIT/TrainMultiTask/baseline.linux.txt)|linux--|Finished Epoch[25 of 25]: [Training] ObjFcn.O = 1.19638334 * 1124823 CE1 = 1.00316416 * 1124823 FER1 = 0.32311039 * 1124823 CE2 = 1.96925583 * 1124823 FER2 = 0.78940509 * 1124823 totalSamplesSeen = 28120575 learningRatePerSample = 7.8124998e-05 epochTime=5.63965||
**Example:** <a name="Examples/Speech/TIMIT/TrainNdlNetwork"></a>Examples/Speech/TIMIT/TrainNdlNetwork  
**Git Hash:** af96f7cce6c3c78a4f1e9315e061291c79360e12  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.txt](../blob/master/Tests/EndToEndTests/Examples/Speech/TIMIT/TrainNdlNetwork/baseline.windows.txt)|windows--|Finished Epoch[25 of 25]: [Training] CE.SM = 0.91771572 * 1124823 Err = 0.29838917 * 1124823 totalSamplesSeen = 28120575 learningRatePerSample = 7.8124998e-005 epochTime=6.58274||
|[baseline.linux.txt](../blob/master/Tests/EndToEndTests/Examples/Speech/TIMIT/TrainNdlNetwork/baseline.linux.txt)|linux--|Finished Epoch[25 of 25]: [Training] CE.SM = 0.91869993 * 1124823 Err = 0.29864165 * 1124823 totalSamplesSeen = 28120575 learningRatePerSample = 7.8124998e-05 epochTime=5.75938||
**Example:** <a name="Examples/Speech/TIMIT/TrainSimpleNetwork"></a>Examples/Speech/TIMIT/TrainSimpleNetwork  
**Git Hash:** af96f7cce6c3c78a4f1e9315e061291c79360e12  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.txt](../blob/master/Tests/EndToEndTests/Examples/Speech/TIMIT/TrainSimpleNetwork/baseline.windows.txt)|windows--|Finished Epoch[25 of 25]: [Training] CrossEntropyWithSoftmax = 0.91771572 * 1124823 EvalErrorPrediction = 0.29838917 * 1124823 totalSamplesSeen = 28120575 learningRatePerSample = 7.8124998e-005 epochTime=6.6864||
|[baseline.linux.txt](../blob/master/Tests/EndToEndTests/Examples/Speech/TIMIT/TrainSimpleNetwork/baseline.linux.txt)|linux--|Finished Epoch[25 of 25]: [Training] CrossEntropyWithSoftmax = 0.91869993 * 1124823 EvalErrorPrediction = 0.29864165 * 1124823 totalSamplesSeen = 28120575 learningRatePerSample = 7.8124998e-05 epochTime=5.7545||
**Example:** <a name="Examples/Speech/TIMIT/TrainWithPreTrain"></a>Examples/Speech/TIMIT/TrainWithPreTrain  
**Git Hash:** af96f7cce6c3c78a4f1e9315e061291c79360e12  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.txt](../blob/master/Tests/EndToEndTests/Examples/Speech/TIMIT/TrainWithPreTrain/baseline.windows.txt)|windows--|Finished Epoch[25 of 25]: [Training] CE.SM = 0.87825818 * 1124823 Err = 0.28625304 * 1124823 totalSamplesSeen = 28120575 learningRatePerSample = 7.8124998e-005 epochTime=6.58182||
|[baseline.linux.txt](../blob/master/Tests/EndToEndTests/Examples/Speech/TIMIT/TrainWithPreTrain/baseline.linux.txt)|linux--|Finished Epoch[25 of 25]: [Training] CE.SM = 0.88017981 * 1124823 Err = 0.28680690 * 1124823 totalSamplesSeen = 28120575 learningRatePerSample = 7.8124998e-05 epochTime=5.81099||
**Example:** <a name="Examples/Speech/TIMIT/WriteBottleneck"></a>Examples/Speech/TIMIT/WriteBottleneck  
**Git Hash:** af96f7cce6c3c78a4f1e9315e061291c79360e12  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.txt](../blob/master/Tests/EndToEndTests/Examples/Speech/TIMIT/WriteBottleneck/baseline.windows.txt)|windows--|Finished Epoch[25 of 25]: [Training] MeanSqErr.MSE = 32.12096125 * 1124823 totalSamplesSeen = 28120575 learningRatePerSample = 0.00039062501 epochTime=18.6746||
|[baseline.linux.txt](../blob/master/Tests/EndToEndTests/Examples/Speech/TIMIT/WriteBottleneck/baseline.linux.txt)|linux--|Finished Epoch[25 of 25]: [Training] MeanSqErr.MSE = 34.21343625 * 1124823 totalSamplesSeen = 28120575 learningRatePerSample = 0.00039062501 epochTime=10.8173||
**Example:** <a name="Examples/Speech/TIMIT/WriteScaledLogLike"></a>Examples/Speech/TIMIT/WriteScaledLogLike  
**Git Hash:** af96f7cce6c3c78a4f1e9315e061291c79360e12  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.txt](../blob/master/Tests/EndToEndTests/Examples/Speech/TIMIT/WriteScaledLogLike/baseline.windows.txt)|windows--|Finished Epoch[25 of 25]: [Training] CrossEntropyWithSoftmax = 0.91771572 * 1124823 EvalErrorPrediction = 0.29838917 * 1124823 totalSamplesSeen = 28120575 learningRatePerSample = 7.8124998e-005 epochTime=8.93897||
|[baseline.linux.txt](../blob/master/Tests/EndToEndTests/Examples/Speech/TIMIT/WriteScaledLogLike/baseline.linux.txt)|linux--|Finished Epoch[25 of 25]: [Training] CrossEntropyWithSoftmax = 0.91869993 * 1124823 EvalErrorPrediction = 0.29864165 * 1124823 totalSamplesSeen = 28120575 learningRatePerSample = 7.8124998e-05 epochTime=5.77104||
**Example:** <a name="Examples/Text/Miscellaneous/SLU"></a>Examples/Text/Miscellaneous/SLU  
**Git Hash:** 163a49b07f300a0a2c74b074373431af0fc6959a  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.cpu.txt](../blob/master/Tests/EndToEndTests/Examples/Text/Miscellaneous/SLU/baseline.windows.cpu.txt)|windows-cpu-|Finished Epoch[11 of 100]: [Training] CrossEntropyWithSoftmax = 2.37671953 * 81 totalSamplesSeen = 891 learningRatePerSample = 1.4901161e-009 epochTime=1.62007|Final Results: Minibatch[1-1]: CrossEntropyWithSoftmax = 2.91502625 * 81 perplexity = 18.4492967|
|[baseline.windows.gpu.txt](../blob/master/Tests/EndToEndTests/Examples/Text/Miscellaneous/SLU/baseline.windows.gpu.txt)|windows-gpu-|Finished Epoch[10 of 100]: [Training] CrossEntropyWithSoftmax = 2.40280001 * 81 totalSamplesSeen = 810 learningRatePerSample = 1.4901161e-009 epochTime=0.527393|Final Results: Minibatch[1-1]: CrossEntropyWithSoftmax = 2.51016198 * 81 perplexity = 12.3069233|
|[baseline.linux.cpu.txt](../blob/master/Tests/EndToEndTests/Examples/Text/Miscellaneous/SLU/baseline.linux.cpu.txt)|linux-cpu-|Finished Epoch[10 of 100]: [Training] CrossEntropyWithSoftmax = 2.41507015 * 81 totalSamplesSeen = 810 learningRatePerSample = 1.4901161e-09 epochTime=1.12499|Final Results: Minibatch[1-1]: CrossEntropyWithSoftmax = 2.50600593 * 81 perplexity = 12.2558813|
|[baseline.linux.gpu.txt](../blob/master/Tests/EndToEndTests/Examples/Text/Miscellaneous/SLU/baseline.linux.gpu.txt)|linux-gpu-|Finished Epoch[10 of 100]: [Training] CrossEntropyWithSoftmax = 2.40280001 * 81 totalSamplesSeen = 810 learningRatePerSample = 1.4901161e-09 epochTime=0.201611|Final Results: Minibatch[1-1]: CrossEntropyWithSoftmax = 2.51016198 * 81 perplexity = 12.3069233|
**Example:** <a name="Examples/Text/PennTreebank/RNN"></a>Examples/Text/PennTreebank/RNN  
**Git Hash:** 163a49b07f300a0a2c74b074373431af0fc6959a  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.cpu.txt](../blob/master/Tests/EndToEndTests/Examples/Text/PennTreebank/RNN/baseline.windows.cpu.txt)|windows-cpu-|Finished Epoch[ 3 of 3]: [Training] TrainNodeClassBasedCrossEntropy = 6.29791242 * 2343 totalSamplesSeen = 6485 learningRatePerSample = 0.025 epochTime=20.4392|Final Results: Minibatch[1-60]: TrainNodeClassBasedCrossEntropy = 6.37875495 * 82402 perplexity = 589.1936779|
|[baseline.windows.gpu.txt](../blob/master/Tests/EndToEndTests/Examples/Text/PennTreebank/RNN/baseline.windows.gpu.txt)|windows-gpu-|Finished Epoch[ 3 of 3]: [Training] TrainNodeClassBasedCrossEntropy = 6.37244085 * 2343 totalSamplesSeen = 6485 learningRatePerSample = 0.025 epochTime=9.56829|Final Results: Minibatch[1-60]: TrainNodeClassBasedCrossEntropy = 6.43454738 * 82402 perplexity = 623.0005387|
|[baseline.linux.cpu.txt](../blob/master/Tests/EndToEndTests/Examples/Text/PennTreebank/RNN/baseline.linux.cpu.txt)|linux-cpu-|Finished Epoch[ 3 of 3]: [Training] TrainNodeClassBasedCrossEntropy = 6.24460230 * 2276 totalSamplesSeen = 6462 learningRatePerSample = 0.025 epochTime=5.80792|Final Results: Minibatch[1-60]: TrainNodeClassBasedCrossEntropy = 6.37864559 * 82402 perplexity = 589.1292433|
|[baseline.linux.gpu.txt](../blob/master/Tests/EndToEndTests/Examples/Text/PennTreebank/RNN/baseline.linux.gpu.txt)|linux-gpu-|Finished Epoch[ 3 of 3]: [Training] TrainNodeClassBasedCrossEntropy = 6.35577811 * 2276 totalSamplesSeen = 6462 learningRatePerSample = 0.050000001 epochTime=1.7793|Final Results: Minibatch[1-60]: TrainNodeClassBasedCrossEntropy = 6.37286543 * 82402 perplexity = 585.7338041|
**Example:** <a name="Image/AlexNet"></a>Image/AlexNet  
**Git Hash:** 571b092d60e131fd529081a5ed52af2dc815dc82  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.debug.gpu.txt](../blob/master/Tests/EndToEndTests/Image/AlexNet/baseline.windows.debug.gpu.txt)|windows-gpu-debug|Finished Epoch[ 3 of 3]: [Training] ce = 6.8854518 err = 0.99799931 learningRatePerSample = 0.00062499999 EpochTime=53.970|Final Results: Minibatch[1-32]: Samples Seen = 500 Err: ErrorPrediction/Sample = 1 errTop5: ErrorPrediction/Sample = 0.992 CE: CrossEntropyWithSoftmax/Sample = 6.9566009 perplexity = 1050.0582|
|[baseline.windows.release.gpu.txt](../blob/master/Tests/EndToEndTests/Image/AlexNet/baseline.windows.release.gpu.txt)|windows-gpu-release|Finished Epoch[ 3 of 3]: [Training] ce = 6.88654161 * 2999 err = 0.99799933 * 2999 totalSamplesSeen = 8997 learningRatePerSample = 0.00062499999 epochTime=13.0423|Final Results: Minibatch[1-32]: err = 0.99800000 * 500 errTop5 = 0.99600000 * 500 ce = 6.94932878 * 500 perplexity = 1042.4497853|
|[baseline.linux.debug.gpu.txt](../blob/master/Tests/EndToEndTests/Image/AlexNet/baseline.linux.debug.gpu.txt)|linux-gpu-debug|Finished Epoch[ 3 of 3]: [Training] ce = 6.884582 err = 0.99799931 learningRatePerSample = 0.00062499999 EpochTime=40.943|Final Results: Minibatch[1-32]: Samples Seen = 500 Err: ErrorPrediction/Sample = 0.998 errTop5: ErrorPrediction/Sample = 0.992 CE: CrossEntropyWithSoftmax/Sample = 6.9591762 perplexity = 1052.766|
|[baseline.linux.release.gpu.txt](../blob/master/Tests/EndToEndTests/Image/AlexNet/baseline.linux.release.gpu.txt)|linux-gpu-release|Finished Epoch[ 3 of 3]: [Training] ce = 6.88608052 * 2999 err = 0.99833278 * 2999 totalSamplesSeen = 8997 learningRatePerSample = 0.00062499999 epochTime=12.1425|Final Results: Minibatch[1-32]: err = 0.99800000 * 500 errTop5 = 0.99400000 * 500 ce = 6.96324823 * 500 perplexity = 1057.0615698|
**Example:** <a name="Image/AlexNet/Composite"></a>Image/AlexNet/Composite  
**Git Hash:** 571b092d60e131fd529081a5ed52af2dc815dc82  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.debug.gpu.txt](../blob/master/Tests/EndToEndTests/Image/AlexNet/Composite/baseline.windows.debug.gpu.txt)|windows-gpu-debug|Finished Epoch[ 3 of 3]: [Training] ce = 6.8854518 err = 0.99799931 learningRatePerSample = 0.00062499999 EpochTime=53.970|Final Results: Minibatch[1-32]: Samples Seen = 500 Err: ErrorPrediction/Sample = 1 errTop5: ErrorPrediction/Sample = 0.992 CE: CrossEntropyWithSoftmax/Sample = 6.9566009 perplexity = 1050.0582|
|[baseline.windows.release.gpu.txt](../blob/master/Tests/EndToEndTests/Image/AlexNet/Composite/baseline.windows.release.gpu.txt)|windows-gpu-release|Finished Epoch[ 3 of 3]: [Training] ce = 6.88654161 * 2999 err = 0.99799933 * 2999 totalSamplesSeen = 8997 learningRatePerSample = 0.00062499999 epochTime=13.0423|Final Results: Minibatch[1-32]: err = 0.99800000 * 500 errTop5 = 0.99600000 * 500 ce = 6.94932878 * 500 perplexity = 1042.4497853|
|[baseline.linux.debug.gpu.txt](../blob/master/Tests/EndToEndTests/Image/AlexNet/Composite/baseline.linux.debug.gpu.txt)|linux-gpu-debug|Finished Epoch[ 3 of 3]: [Training] ce = 6.884582 err = 0.99799931 learningRatePerSample = 0.00062499999 EpochTime=40.943|Final Results: Minibatch[1-32]: Samples Seen = 500 Err: ErrorPrediction/Sample = 0.998 errTop5: ErrorPrediction/Sample = 0.992 CE: CrossEntropyWithSoftmax/Sample = 6.9591762 perplexity = 1052.766|
|[baseline.linux.release.gpu.txt](../blob/master/Tests/EndToEndTests/Image/AlexNet/Composite/baseline.linux.release.gpu.txt)|linux-gpu-release|Finished Epoch[ 3 of 3]: [Training] ce = 6.88608052 * 2999 err = 0.99833278 * 2999 totalSamplesSeen = 8997 learningRatePerSample = 0.00062499999 epochTime=12.1425|Final Results: Minibatch[1-32]: err = 0.99800000 * 500 errTop5 = 0.99400000 * 500 ce = 6.96324823 * 500 perplexity = 1057.0615698|
**Example:** <a name="Image/QuickE2E"></a>Image/QuickE2E  
**Git Hash:** 571b092d60e131fd529081a5ed52af2dc815dc82  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.txt](../blob/master/Tests/EndToEndTests/Image/QuickE2E/baseline.windows.txt)|windows--|Finished Epoch[ 5 of 5]: [Training] ce = 2.3333784 * 1000 err = 0.9 learningRatePerSample = 2e-006 EpochTime=0.44655|Final Results: Minibatch[1-1]: * 100 * 100 err: ErrorPrediction/Sample = 0.9 ce: CrossEntropyWithSoftmax/Sample = 2.3327824 perplexity = 10.306579|
|[baseline.linux.txt](../blob/master/Tests/EndToEndTests/Image/QuickE2E/baseline.linux.txt)|linux--|Finished Epoch[ 5 of 5]: [Training] ce = 2.32253198 * 1000 err = 0.90000000 * 1000 totalSamplesSeen = 5000 learningRatePerSample = 2e-06 epochTime=0.175781|Final Results: Minibatch[1-1]: err = 0.90000000 * 100 ce = 2.32170486 * 100 perplexity = 10.1930372|
**Example:** <a name="ModelExport/Model1"></a>ModelExport/Model1  
**Git Hash:**   
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
**Example:** <a name="ParallelTraining/NoQuantization/DoublePrecision"></a>ParallelTraining/NoQuantization/DoublePrecision  
**Git Hash:** 571b092d60e131fd529081a5ed52af2dc815dc82  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.cpu.txt](../blob/master/Tests/EndToEndTests/ParallelTraining/NoQuantization/DoublePrecision/baseline.windows.cpu.txt)|windows-cpu-|Finished Epoch[ 4 of 4]: [Training] CrossEntropyWithSoftmax = 0.15907200 * 10000 EvalErrorPrediction = 0.07740000 * 10000 totalSamplesSeen = 40000 learningRatePerSample = 0.0080000004 epochTime=0.41825||
|[baseline.windows.gpu.txt](../blob/master/Tests/EndToEndTests/ParallelTraining/NoQuantization/DoublePrecision/baseline.windows.gpu.txt)|windows-gpu-|Finished Epoch[ 4 of 4]: [Training] CrossEntropyWithSoftmax = 0.15920517 * 10000 EvalErrorPrediction = 0.07660000 * 10000 totalSamplesSeen = 40000 learningRatePerSample = 0.0080000004 epochTime=1.82546||
|[baseline.cpu.txt](../blob/master/Tests/EndToEndTests/ParallelTraining/NoQuantization/DoublePrecision/baseline.cpu.txt)|-cpu-|Finished Epoch[ 4 of 4]: [Training] CrossEntropyWithSoftmax = 0.15919599 * 10000 EvalErrorPrediction = 0.07650000 * 10000 totalSamplesSeen = 40000 learningRatePerSample = 0.0080000004 epochTime=11.6||
|[baseline.gpu.txt](../blob/master/Tests/EndToEndTests/ParallelTraining/NoQuantization/DoublePrecision/baseline.gpu.txt)|-gpu-|Finished Epoch[ 4 of 4]: [Training] CrossEntropyWithSoftmax = 0.15920517 * 10000 EvalErrorPrediction = 0.07660000 * 10000 totalSamplesSeen = 40000 learningRatePerSample = 0.0080000004 epochTime=1.11315||
**Example:** <a name="ParallelTraining/NoQuantization/SinglePrecision"></a>ParallelTraining/NoQuantization/SinglePrecision  
**Git Hash:** 571b092d60e131fd529081a5ed52af2dc815dc82  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.cpu.txt](../blob/master/Tests/EndToEndTests/ParallelTraining/NoQuantization/SinglePrecision/baseline.windows.cpu.txt)|windows-cpu-|Finished Epoch[ 4 of 4]: [Training] CrossEntropyWithSoftmax = 0.15907200 * 10000 EvalErrorPrediction = 0.07740000 * 10000 totalSamplesSeen = 40000 learningRatePerSample = 0.0080000004 epochTime=0.39853||
|[baseline.windows.gpu.txt](../blob/master/Tests/EndToEndTests/ParallelTraining/NoQuantization/SinglePrecision/baseline.windows.gpu.txt)|windows-gpu-|Finished Epoch[ 4 of 4]: [Training] CrossEntropyWithSoftmax = 0.15914931 * 10000 EvalErrorPrediction = 0.07670000 * 10000 totalSamplesSeen = 40000 learningRatePerSample = 0.0080000004 epochTime=1.641||
|[baseline.cpu.txt](../blob/master/Tests/EndToEndTests/ParallelTraining/NoQuantization/SinglePrecision/baseline.cpu.txt)|-cpu-|Finished Epoch[ 4 of 4]: [Training] CrossEntropyWithSoftmax = 0.15888378 * 10000 EvalErrorPrediction = 0.07650000 * 10000 totalSamplesSeen = 40000 learningRatePerSample = 0.0080000004 epochTime=15.5496||
|[baseline.gpu.txt](../blob/master/Tests/EndToEndTests/ParallelTraining/NoQuantization/SinglePrecision/baseline.gpu.txt)|-gpu-|Finished Epoch[ 4 of 4]: [Training] CrossEntropyWithSoftmax = 0.15914931 * 10000 EvalErrorPrediction = 0.07670000 * 10000 totalSamplesSeen = 40000 learningRatePerSample = 0.0080000004 epochTime=1.01131||
**Example:** <a name="Speech/DNN/DiscriminativePreTraining"></a>Speech/DNN/DiscriminativePreTraining  
**Git Hash:** 571b092d60e131fd529081a5ed52af2dc815dc82  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/DNN/DiscriminativePreTraining/baseline.windows.gpu.txt)|windows-gpu-|Finished Epoch[ 4 of 4]: [Training] ce = 0.99611807 * 81920 err = 0.31303711 * 81920 totalSamplesSeen = 327680 learningRatePerSample = 0.003125 epochTime=1.42049||
|[baseline.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/DNN/DiscriminativePreTraining/baseline.gpu.txt)|-gpu-|Finished Epoch[ 4 of 4]: [Training] ce = 1.00739784 * 81920 err = 0.31477051 * 81920 totalSamplesSeen = 327680 learningRatePerSample = 0.003125 epochTime=0.442421||
**Example:** <a name="Speech/DNN/Dropout"></a>Speech/DNN/Dropout  
**Git Hash:** 305216382f85afd3808b592ef3fff0c7eb0d5743  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.cpu.txt](../blob/master/Tests/EndToEndTests/Speech/DNN/Dropout/baseline.windows.cpu.txt)|windows-cpu-|Finished Epoch[ 5 of 5]: [Training] ce = 2.48192216 * 20480 err = 0.63940430 * 20480 totalSamplesSeen = 102400 learningRatePerSample = 0.001953125 epochTime=5.99583||
|[baseline.windows.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/DNN/Dropout/baseline.windows.gpu.txt)|windows-gpu-|Finished Epoch[ 5 of 5]: [Training] ce = 2.25254393 * 20480 err = 0.59555664 * 20480 totalSamplesSeen = 102400 learningRatePerSample = 0.001953125 epochTime=2.27083||
|[baseline.cpu.txt](../blob/master/Tests/EndToEndTests/Speech/DNN/Dropout/baseline.cpu.txt)|-cpu-|Finished Epoch[ 5 of 5]: [Training] ce = 2.49123408 * 20480 err = 0.63129883 * 20480 totalSamplesSeen = 102400 learningRatePerSample = 0.001953125 epochTime=16.7504||
|[baseline.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/DNN/Dropout/baseline.gpu.txt)|-gpu-|Finished Epoch[ 5 of 5]: [Training] ce = 2.49623763 * 20480 err = 0.63666992 * 20480 totalSamplesSeen = 102400 learningRatePerSample = 0.001953125 epochTime=1.66254||
**Example:** <a name="Speech/DNN/Parallel1BitQuantization"></a>Speech/DNN/Parallel1BitQuantization  
**Git Hash:** 571b092d60e131fd529081a5ed52af2dc815dc82  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.cpu.txt](../blob/master/Tests/EndToEndTests/Speech/DNN/Parallel1BitQuantization/baseline.windows.cpu.txt)|windows-cpu-|Finished Epoch[ 3 of 3]: [Training] CrossEntropyWithSoftmax = 1.91725561 * 20480 EvalErrorPrediction = 0.53793945 * 20480 totalSamplesSeen = 61440 learningRatePerSample = 9.7656251e-005 epochTime=1685.84||
|[baseline.windows.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/DNN/Parallel1BitQuantization/baseline.windows.gpu.txt)|windows-gpu-|Finished Epoch[ 3 of 3]: [Training] CrossEntropyWithSoftmax = 1.90451405 * 20480 EvalErrorPrediction = 0.52109375 * 20480 totalSamplesSeen = 61440 learningRatePerSample = 9.7656251e-005 epochTime=3.13186||
|[baseline.cpu.txt](../blob/master/Tests/EndToEndTests/Speech/DNN/Parallel1BitQuantization/baseline.cpu.txt)|-cpu-|Finished Epoch[ 3 of 3]: [Training] CrossEntropyWithSoftmax = 1.94836183 * 20480 EvalErrorPrediction = 0.53447266 * 20480 totalSamplesSeen = 61440 learningRatePerSample = 9.7656251e-05 epochTime=4.47496||
|[baseline.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/DNN/Parallel1BitQuantization/baseline.gpu.txt)|-gpu-|Finished Epoch[ 3 of 3]: [Training] CrossEntropyWithSoftmax = 1.95965035 * 20480 EvalErrorPrediction = 0.53989258 * 20480 totalSamplesSeen = 61440 learningRatePerSample = 9.7656251e-05 epochTime=0.570665||
**Example:** <a name="Speech/DNN/ParallelBM"></a>Speech/DNN/ParallelBM  
**Git Hash:** 3a226dd79b169df8d3bdab8a580c15ef9cefeed8  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.cpu.txt](../blob/master/Tests/EndToEndTests/Speech/DNN/ParallelBM/baseline.windows.cpu.txt)|windows-cpu-|Finished Epoch[ 5 of 5]: [Training] CrossEntropyWithSoftmax = 1.80187852 * 20480 EvalErrorPrediction = 0.49741211 * 20480 totalSamplesSeen = 102400 learningRatePerSample = 9.7656251e-005 epochTime=4.09182||
|[baseline.windows.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/DNN/ParallelBM/baseline.windows.gpu.txt)|windows-gpu-|Finished Epoch[ 5 of 5]: [Training] CrossEntropyWithSoftmax = 1.79332051 * 20480 EvalErrorPrediction = 0.49741211 * 20480 totalSamplesSeen = 102400 learningRatePerSample = 9.7656251e-005 epochTime=2.92687||
|[baseline.linux.cpu.txt](../blob/master/Tests/EndToEndTests/Speech/DNN/ParallelBM/baseline.linux.cpu.txt)|linux-cpu-|Finished Epoch[ 5 of 5]: [Training] CrossEntropyWithSoftmax = 1.85586598 * 20480 EvalErrorPrediction = 0.51577148 * 20480 totalSamplesSeen = 102400 learningRatePerSample = 1.4901161e-09 epochTime=10.396||
|[baseline.linux.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/DNN/ParallelBM/baseline.linux.gpu.txt)|linux-gpu-|Finished Epoch[ 5 of 5]: [Training] CrossEntropyWithSoftmax = 1.84658431 * 20480 EvalErrorPrediction = 0.51127930 * 20480 totalSamplesSeen = 102400 learningRatePerSample = 1.4901161e-09 epochTime=1.09275||
**Example:** <a name="Speech/DNN/ParallelBufferedAsyncGradientAggregation"></a>Speech/DNN/ParallelBufferedAsyncGradientAggregation  
**Git Hash:** 571b092d60e131fd529081a5ed52af2dc815dc82  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.cpu.txt](../blob/master/Tests/EndToEndTests/Speech/DNN/ParallelBufferedAsyncGradientAggregation/baseline.windows.cpu.txt)|windows-cpu-|Finished Epoch[ 4 of 4]: [Training] CrossEntropyWithSoftmax = 1.91606100 * 20480 EvalErrorPrediction = 0.52392578 * 20480 totalSamplesSeen = 81920 learningRatePerSample = 9.7656251e-005 epochTime=6.53811||
|[baseline.windows.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/DNN/ParallelBufferedAsyncGradientAggregation/baseline.windows.gpu.txt)|windows-gpu-|Finished Epoch[ 4 of 4]: [Training] CrossEntropyWithSoftmax = 1.92947846 * 20480 EvalErrorPrediction = 0.53051758 * 20480 totalSamplesSeen = 81920 learningRatePerSample = 9.7656251e-005 epochTime=3.06659||
|[baseline.cpu.txt](../blob/master/Tests/EndToEndTests/Speech/DNN/ParallelBufferedAsyncGradientAggregation/baseline.cpu.txt)|-cpu-|Finished Epoch[ 4 of 4]: [Training] CrossEntropyWithSoftmax = 2.04741166 * 20480 EvalErrorPrediction = 0.54687500 * 20480 totalSamplesSeen = 81920 learningRatePerSample = 9.7656251e-05 epochTime=4.43728||
|[baseline.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/DNN/ParallelBufferedAsyncGradientAggregation/baseline.gpu.txt)|-gpu-|Finished Epoch[ 4 of 4]: [Training] CrossEntropyWithSoftmax = 1.98299829 * 20480 EvalErrorPrediction = 0.54199219 * 20480 totalSamplesSeen = 81920 learningRatePerSample = 9.7656251e-05 epochTime=0.545322||
**Example:** <a name="Speech/DNN/ParallelCrossValidation"></a>Speech/DNN/ParallelCrossValidation  
**Git Hash:** 571b092d60e131fd529081a5ed52af2dc815dc82  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.cpu.txt](../blob/master/Tests/EndToEndTests/Speech/DNN/ParallelCrossValidation/baseline.windows.cpu.txt)|windows-cpu-|Finished Epoch[ 3 of 3]: [Training] CrossEntropyWithSoftmax = 1.88989474 * 20480 EvalErrorPrediction = 0.52172852 * 20480 totalSamplesSeen = 61440 learningRatePerSample = 9.7656251e-005 epochTime=2.36|Final Results: Minibatch[1-83]: CrossEntropyWithSoftmax = 1.85215758 * 83050 perplexity = 6.37355618 EvalErrorPrediction = 0.50912703 * 8305|
|[baseline.windows.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/DNN/ParallelCrossValidation/baseline.windows.gpu.txt)|windows-gpu-|Finished Epoch[ 3 of 3]: [Training] CrossEntropyWithSoftmax = 1.88166753 * 20480 EvalErrorPrediction = 0.51972656 * 20480 totalSamplesSeen = 61440 learningRatePerSample = 9.7656251e-005 epochTime=0.659364|Final Results: Minibatch[1-83]: CrossEntropyWithSoftmax = 1.84584146 * 83050 perplexity = 6.33342685 EvalErrorPrediction = 0.50965683 * 8305|
|[baseline.cpu.txt](../blob/master/Tests/EndToEndTests/Speech/DNN/ParallelCrossValidation/baseline.cpu.txt)|-cpu-|Finished Epoch[ 3 of 3]: [Training] CrossEntropyWithSoftmax = 1.90566090 * 20480 EvalErrorPrediction = 0.52563477 * 20480 totalSamplesSeen = 61440 learningRatePerSample = 9.7656251e-05 epochTime=7.94927|Final Results: Minibatch[1-83]: CrossEntropyWithSoftmax = 1.87717371 * 83050 perplexity = 6.53500893 EvalErrorPrediction = 0.51938591 * 8305|
|[baseline.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/DNN/ParallelCrossValidation/baseline.gpu.txt)|-gpu-|Finished Epoch[ 3 of 3]: [Training] CrossEntropyWithSoftmax = 1.89523654 * 20480 EvalErrorPrediction = 0.52250977 * 20480 totalSamplesSeen = 61440 learningRatePerSample = 9.7656251e-05 epochTime=0.538466|Final Results: Minibatch[1-83]: CrossEntropyWithSoftmax = 1.86782139 * 83050 perplexity = 6.47417631 EvalErrorPrediction = 0.51708609 * 8305|
**Example:** <a name="Speech/DNN/ParallelNoQuantization"></a>Speech/DNN/ParallelNoQuantization  
**Git Hash:** 571b092d60e131fd529081a5ed52af2dc815dc82  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.cpu.txt](../blob/master/Tests/EndToEndTests/Speech/DNN/ParallelNoQuantization/baseline.windows.cpu.txt)|windows-cpu-|Finished Epoch[ 3 of 3]: [Training] CrossEntropyWithSoftmax = 1.88989253 * 20480 EvalErrorPrediction = 0.52172852 * 20480 totalSamplesSeen = 61440 learningRatePerSample = 9.7656251e-005 epochTime=3.64446||
|[baseline.windows.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/DNN/ParallelNoQuantization/baseline.windows.gpu.txt)|windows-gpu-|Finished Epoch[ 3 of 3]: [Training] CrossEntropyWithSoftmax = 1.87055844 * 20480 EvalErrorPrediction = 0.51860352 * 20480 totalSamplesSeen = 61440 learningRatePerSample = 9.7656251e-005 epochTime=0.248275||
|[baseline.cpu.txt](../blob/master/Tests/EndToEndTests/Speech/DNN/ParallelNoQuantization/baseline.cpu.txt)|-cpu-|Finished Epoch[ 3 of 3]: [Training] CrossEntropyWithSoftmax = 1.91506475 * 20480 EvalErrorPrediction = 0.52836914 * 20480 totalSamplesSeen = 61440 learningRatePerSample = 9.7656251e-05 epochTime=4.75821||
|[baseline.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/DNN/ParallelNoQuantization/baseline.gpu.txt)|-gpu-|Finished Epoch[ 3 of 3]: [Training] CrossEntropyWithSoftmax = 1.87008058 * 20480 EvalErrorPrediction = 0.51840820 * 20480 totalSamplesSeen = 61440 learningRatePerSample = 9.7656251e-05 epochTime=0.43352||
**Example:** <a name="Speech/DNN/ParallelNoQuantizationBufferedAsyncGradientAggregation"></a>Speech/DNN/ParallelNoQuantizationBufferedAsyncGradientAggregation  
**Git Hash:** f88156c7f48e6418e0e5e2998e159c54aaca3c1d  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.cpu.txt](../blob/master/Tests/EndToEndTests/Speech/DNN/ParallelNoQuantizationBufferedAsyncGradientAggregation/baseline.windows.cpu.txt)|windows-cpu-|Finished Epoch[ 4 of 4]: [Training] CrossEntropyWithSoftmax = 1.88941123 * 20480 EvalErrorPrediction = 0.51376953 * 20480 totalSamplesSeen = 81920 learningRatePerSample = 9.7656251e-005 epochTime=6.03215||
|[baseline.windows.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/DNN/ParallelNoQuantizationBufferedAsyncGradientAggregation/baseline.windows.gpu.txt)|windows-gpu-|Finished Epoch[ 4 of 4]: [Training] CrossEntropyWithSoftmax = 1.88285599 * 20480 EvalErrorPrediction = 0.51445312 * 20480 totalSamplesSeen = 81920 learningRatePerSample = 9.7656251e-005 epochTime=3.1024||
|[baseline.cpu.txt](../blob/master/Tests/EndToEndTests/Speech/DNN/ParallelNoQuantizationBufferedAsyncGradientAggregation/baseline.cpu.txt)|-cpu-|Finished Epoch[ 4 of 4]: [Training] CrossEntropyWithSoftmax = 1.90474356 EvalErrorPrediction = 0.52290039 learningRatePerSample = 9.7656251e-05 EpochTime=6.8479||
|[baseline.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/DNN/ParallelNoQuantizationBufferedAsyncGradientAggregation/baseline.gpu.txt)|-gpu-|Finished Epoch[ 4 of 4]: [Training] CrossEntropyWithSoftmax = 1.89248911 EvalErrorPrediction = 0.51933594 learningRatePerSample = 9.7656251e-05 EpochTime=1.1080||
**Example:** <a name="Speech/DNN/PlotDNN"></a>Speech/DNN/PlotDNN  
**Git Hash:** 4e90a514120ae6033d9bfa88b3ba296bfae0d559  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.txt](../blob/master/Tests/EndToEndTests/Speech/DNN/PlotDNN/baseline.txt)|--|Finished Epoch[ 1 of 1]: [Training] CrossEntropyWithSoftmax = 4.2283239 * 4096 EvalErrorPrediction = 0.89477539 learningRatePerSample = 0.00390625 EpochTime=0.59126||
**Example:** <a name="Speech/DNN/SequenceTraining"></a>Speech/DNN/SequenceTraining  
**Git Hash:** 571b092d60e131fd529081a5ed52af2dc815dc82  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/DNN/SequenceTraining/baseline.windows.gpu.txt)|windows-gpu-|Finished Epoch[ 3 of 3]: [Training] ce = 0.08329045 * 81798 err = 0.31113230 * 81798 totalSamplesSeen = 246196 learningRatePerSample = 2e-006 epochTime=15.5029||
|[baseline.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/DNN/SequenceTraining/baseline.gpu.txt)|-gpu-|Finished Epoch[ 3 of 3]: [Training] ce = 0.08264888 * 81970 err = 0.32607051 * 81970 totalSamplesSeen = 246320 learningRatePerSample = 2e-06 epochTime=6.87482||
**Example:** <a name="Speech/DNN/WriteCommand"></a>Speech/DNN/WriteCommand  
**Git Hash:** 571b092d60e131fd529081a5ed52af2dc815dc82  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.cpu.txt](../blob/master/Tests/EndToEndTests/Speech/DNN/WriteCommand/baseline.windows.cpu.txt)|windows-cpu-|Finished Epoch[ 3 of 3]: [Training] CrossEntropyWithSoftmax = 1.88989258 * 20480 EvalErrorPrediction = 0.52172852 * 20480 totalSamplesSeen = 61440 learningRatePerSample = 9.7656251e-005 epochTime=1.27525||
|[baseline.windows.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/DNN/WriteCommand/baseline.windows.gpu.txt)|windows-gpu-|Finished Epoch[ 3 of 3]: [Training] CrossEntropyWithSoftmax = 1.87055817 * 20480 EvalErrorPrediction = 0.51860352 * 20480 totalSamplesSeen = 61440 learningRatePerSample = 9.7656251e-005 epochTime=0.24427||
|[baseline.cpu.txt](../blob/master/Tests/EndToEndTests/Speech/DNN/WriteCommand/baseline.cpu.txt)|-cpu-|Finished Epoch[ 3 of 3]: [Training] CrossEntropyWithSoftmax = 1.91506481 * 20480 EvalErrorPrediction = 0.52836914 * 20480 totalSamplesSeen = 61440 learningRatePerSample = 9.7656251e-05 epochTime=1.13363||
|[baseline.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/DNN/WriteCommand/baseline.gpu.txt)|-gpu-|Finished Epoch[ 3 of 3]: [Training] CrossEntropyWithSoftmax = 1.87008057 * 20480 EvalErrorPrediction = 0.51840820 * 20480 totalSamplesSeen = 61440 learningRatePerSample = 9.7656251e-05 epochTime=0.067301||
**Example:** <a name="Speech/ExperimentalHtkmlfReader/DNN/DiscriminativePreTraining"></a>Speech/ExperimentalHtkmlfReader/DNN/DiscriminativePreTraining  
**Git Hash:** 571b092d60e131fd529081a5ed52af2dc815dc82  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/DNN/DiscriminativePreTraining/baseline.windows.gpu.txt)|windows-gpu-|Finished Epoch[ 4 of 4]: [Training] ce = 0.99611807 * 81920 err = 0.31303711 * 81920 totalSamplesSeen = 327680 learningRatePerSample = 0.003125 epochTime=1.42049||
|[baseline.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/DNN/DiscriminativePreTraining/baseline.gpu.txt)|-gpu-|Finished Epoch[ 4 of 4]: [Training] ce = 1.00739784 * 81920 err = 0.31477051 * 81920 totalSamplesSeen = 327680 learningRatePerSample = 0.003125 epochTime=0.442421||
**Example:** <a name="Speech/ExperimentalHtkmlfReader/DNN/Parallel1BitQuantization"></a>Speech/ExperimentalHtkmlfReader/DNN/Parallel1BitQuantization  
**Git Hash:** 571b092d60e131fd529081a5ed52af2dc815dc82  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.cpu.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/DNN/Parallel1BitQuantization/baseline.windows.cpu.txt)|windows-cpu-|Finished Epoch[ 3 of 3]: [Training] CrossEntropyWithSoftmax = 1.91725561 * 20480 EvalErrorPrediction = 0.53793945 * 20480 totalSamplesSeen = 61440 learningRatePerSample = 9.7656251e-005 epochTime=1685.84||
|[baseline.windows.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/DNN/Parallel1BitQuantization/baseline.windows.gpu.txt)|windows-gpu-|Finished Epoch[ 3 of 3]: [Training] CrossEntropyWithSoftmax = 1.90451405 * 20480 EvalErrorPrediction = 0.52109375 * 20480 totalSamplesSeen = 61440 learningRatePerSample = 9.7656251e-005 epochTime=3.13186||
|[baseline.cpu.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/DNN/Parallel1BitQuantization/baseline.cpu.txt)|-cpu-|Finished Epoch[ 3 of 3]: [Training] CrossEntropyWithSoftmax = 1.94836183 * 20480 EvalErrorPrediction = 0.53447266 * 20480 totalSamplesSeen = 61440 learningRatePerSample = 9.7656251e-05 epochTime=4.47496||
|[baseline.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/DNN/Parallel1BitQuantization/baseline.gpu.txt)|-gpu-|Finished Epoch[ 3 of 3]: [Training] CrossEntropyWithSoftmax = 1.95965035 * 20480 EvalErrorPrediction = 0.53989258 * 20480 totalSamplesSeen = 61440 learningRatePerSample = 9.7656251e-05 epochTime=0.570665||
**Example:** <a name="Speech/ExperimentalHtkmlfReader/DNN/ParallelBufferedAsyncGradientAggregation"></a>Speech/ExperimentalHtkmlfReader/DNN/ParallelBufferedAsyncGradientAggregation  
**Git Hash:** 571b092d60e131fd529081a5ed52af2dc815dc82  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.cpu.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/DNN/ParallelBufferedAsyncGradientAggregation/baseline.windows.cpu.txt)|windows-cpu-|Finished Epoch[ 4 of 4]: [Training] CrossEntropyWithSoftmax = 1.91606100 * 20480 EvalErrorPrediction = 0.52392578 * 20480 totalSamplesSeen = 81920 learningRatePerSample = 9.7656251e-005 epochTime=6.53811||
|[baseline.windows.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/DNN/ParallelBufferedAsyncGradientAggregation/baseline.windows.gpu.txt)|windows-gpu-|Finished Epoch[ 4 of 4]: [Training] CrossEntropyWithSoftmax = 1.92947846 * 20480 EvalErrorPrediction = 0.53051758 * 20480 totalSamplesSeen = 81920 learningRatePerSample = 9.7656251e-005 epochTime=3.06659||
|[baseline.cpu.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/DNN/ParallelBufferedAsyncGradientAggregation/baseline.cpu.txt)|-cpu-|Finished Epoch[ 4 of 4]: [Training] CrossEntropyWithSoftmax = 2.04741166 * 20480 EvalErrorPrediction = 0.54687500 * 20480 totalSamplesSeen = 81920 learningRatePerSample = 9.7656251e-05 epochTime=4.43728||
|[baseline.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/DNN/ParallelBufferedAsyncGradientAggregation/baseline.gpu.txt)|-gpu-|Finished Epoch[ 4 of 4]: [Training] CrossEntropyWithSoftmax = 1.98299829 * 20480 EvalErrorPrediction = 0.54199219 * 20480 totalSamplesSeen = 81920 learningRatePerSample = 9.7656251e-05 epochTime=0.545322||
**Example:** <a name="Speech/ExperimentalHtkmlfReader/DNN/ParallelNoQuantization"></a>Speech/ExperimentalHtkmlfReader/DNN/ParallelNoQuantization  
**Git Hash:** 571b092d60e131fd529081a5ed52af2dc815dc82  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.cpu.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/DNN/ParallelNoQuantization/baseline.windows.cpu.txt)|windows-cpu-|Finished Epoch[ 3 of 3]: [Training] CrossEntropyWithSoftmax = 1.88989253 * 20480 EvalErrorPrediction = 0.52172852 * 20480 totalSamplesSeen = 61440 learningRatePerSample = 9.7656251e-005 epochTime=3.64446||
|[baseline.windows.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/DNN/ParallelNoQuantization/baseline.windows.gpu.txt)|windows-gpu-|Finished Epoch[ 3 of 3]: [Training] CrossEntropyWithSoftmax = 1.87055844 * 20480 EvalErrorPrediction = 0.51860352 * 20480 totalSamplesSeen = 61440 learningRatePerSample = 9.7656251e-005 epochTime=0.248275||
|[baseline.cpu.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/DNN/ParallelNoQuantization/baseline.cpu.txt)|-cpu-|Finished Epoch[ 3 of 3]: [Training] CrossEntropyWithSoftmax = 1.91506475 * 20480 EvalErrorPrediction = 0.52836914 * 20480 totalSamplesSeen = 61440 learningRatePerSample = 9.7656251e-05 epochTime=4.75821||
|[baseline.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/DNN/ParallelNoQuantization/baseline.gpu.txt)|-gpu-|Finished Epoch[ 3 of 3]: [Training] CrossEntropyWithSoftmax = 1.87008058 * 20480 EvalErrorPrediction = 0.51840820 * 20480 totalSamplesSeen = 61440 learningRatePerSample = 9.7656251e-05 epochTime=0.43352||
**Example:** <a name="Speech/ExperimentalHtkmlfReader/DNN/ParallelNoQuantizationBufferedAsyncGradientAggregation"></a>Speech/ExperimentalHtkmlfReader/DNN/ParallelNoQuantizationBufferedAsyncGradientAggregation  
**Git Hash:** f88156c7f48e6418e0e5e2998e159c54aaca3c1d  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.cpu.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/DNN/ParallelNoQuantizationBufferedAsyncGradientAggregation/baseline.windows.cpu.txt)|windows-cpu-|Finished Epoch[ 4 of 4]: [Training] CrossEntropyWithSoftmax = 1.88941123 * 20480 EvalErrorPrediction = 0.51376953 * 20480 totalSamplesSeen = 81920 learningRatePerSample = 9.7656251e-005 epochTime=6.03215||
|[baseline.windows.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/DNN/ParallelNoQuantizationBufferedAsyncGradientAggregation/baseline.windows.gpu.txt)|windows-gpu-|Finished Epoch[ 4 of 4]: [Training] CrossEntropyWithSoftmax = 1.88285599 * 20480 EvalErrorPrediction = 0.51445312 * 20480 totalSamplesSeen = 81920 learningRatePerSample = 9.7656251e-005 epochTime=3.1024||
|[baseline.cpu.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/DNN/ParallelNoQuantizationBufferedAsyncGradientAggregation/baseline.cpu.txt)|-cpu-|Finished Epoch[ 4 of 4]: [Training] CrossEntropyWithSoftmax = 1.90474356 EvalErrorPrediction = 0.52290039 learningRatePerSample = 9.7656251e-05 EpochTime=6.8479||
|[baseline.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/DNN/ParallelNoQuantizationBufferedAsyncGradientAggregation/baseline.gpu.txt)|-gpu-|Finished Epoch[ 4 of 4]: [Training] CrossEntropyWithSoftmax = 1.89248911 EvalErrorPrediction = 0.51933594 learningRatePerSample = 9.7656251e-05 EpochTime=1.1080||
**Example:** <a name="Speech/ExperimentalHtkmlfReader/DNN/WriteCommand"></a>Speech/ExperimentalHtkmlfReader/DNN/WriteCommand  
**Git Hash:** 571b092d60e131fd529081a5ed52af2dc815dc82  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.cpu.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/DNN/WriteCommand/baseline.windows.cpu.txt)|windows-cpu-|Finished Epoch[ 3 of 3]: [Training] CrossEntropyWithSoftmax = 1.88989258 * 20480 EvalErrorPrediction = 0.52172852 * 20480 totalSamplesSeen = 61440 learningRatePerSample = 9.7656251e-005 epochTime=1.27525||
|[baseline.windows.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/DNN/WriteCommand/baseline.windows.gpu.txt)|windows-gpu-|Finished Epoch[ 3 of 3]: [Training] CrossEntropyWithSoftmax = 1.87055817 * 20480 EvalErrorPrediction = 0.51860352 * 20480 totalSamplesSeen = 61440 learningRatePerSample = 9.7656251e-005 epochTime=0.24427||
|[baseline.cpu.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/DNN/WriteCommand/baseline.cpu.txt)|-cpu-|Finished Epoch[ 3 of 3]: [Training] CrossEntropyWithSoftmax = 1.91506481 * 20480 EvalErrorPrediction = 0.52836914 * 20480 totalSamplesSeen = 61440 learningRatePerSample = 9.7656251e-05 epochTime=1.13363||
|[baseline.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/DNN/WriteCommand/baseline.gpu.txt)|-gpu-|Finished Epoch[ 3 of 3]: [Training] CrossEntropyWithSoftmax = 1.87008057 * 20480 EvalErrorPrediction = 0.51840820 * 20480 totalSamplesSeen = 61440 learningRatePerSample = 9.7656251e-05 epochTime=0.067301||
**Example:** <a name="Speech/ExperimentalHtkmlfReader/LSTM/FullUtterance"></a>Speech/ExperimentalHtkmlfReader/LSTM/FullUtterance  
**Git Hash:** f791064dc55b8bbbfbccf5265cb68431019ff646  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.cpu.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/LSTM/FullUtterance/baseline.windows.cpu.txt)|windows-cpu-|Finished Epoch[ 2 of 2]: [Training] ce = 4.06951430 * 2650 err = 0.88188679 * 2650 totalSamplesSeen = 5254 learningRatePerSample = 0.025 epochTime=19.4551||
|[baseline.windows.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/LSTM/FullUtterance/baseline.windows.gpu.txt)|windows-gpu-|Finished Epoch[ 2 of 2]: [Training] ce = 4.06951430 * 2650 err = 0.88188679 * 2650 totalSamplesSeen = 5254 learningRatePerSample = 0.025 epochTime=19.4179||
|[baseline.cpu.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/LSTM/FullUtterance/baseline.cpu.txt)|-cpu-|Finished Epoch[ 2 of 2]: [Training] ce = 4.11437621 * 2590 err = 0.90965251 * 2590 totalSamplesSeen = 5188 learningRatePerSample = 0.025 epochTime=12.384||
|[baseline.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/LSTM/FullUtterance/baseline.gpu.txt)|-gpu-|Finished Epoch[ 2 of 2]: [Training] ce = 4.11437621 * 2590 err = 0.90965251 * 2590 totalSamplesSeen = 5188 learningRatePerSample = 0.025 epochTime=7.65805||
**Example:** <a name="Speech/ExperimentalHtkmlfReader/LSTM/Truncated"></a>Speech/ExperimentalHtkmlfReader/LSTM/Truncated  
**Git Hash:** 571b092d60e131fd529081a5ed52af2dc815dc82  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.cpu.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/LSTM/Truncated/baseline.windows.cpu.txt)|windows-cpu-|Finished Epoch[ 4 of 4]: [Training] ce = 4.10103630 * 20474 err = 0.86705089 * 20474 totalSamplesSeen = 82028 learningRatePerSample = 0.00078125001 epochTime=48.0242||
|[baseline.windows.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/LSTM/Truncated/baseline.windows.gpu.txt)|windows-gpu-|Finished Epoch[ 4 of 4]: [Training] ce = 4.10103630 * 20474 err = 0.86705089 * 20474 totalSamplesSeen = 82028 learningRatePerSample = 0.00078125001 epochTime=7.88547||
|[baseline.cpu.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/LSTM/Truncated/baseline.cpu.txt)|-cpu-|Finished Epoch[ 4 of 4]: [Training] ce = 4.09726114 * 20366 err = 0.86727880 * 20366 totalSamplesSeen = 82028 learningRatePerSample = 0.00078125001 epochTime=42.9924||
|[baseline.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/LSTM/Truncated/baseline.gpu.txt)|-gpu-|Finished Epoch[ 4 of 4]: [Training] ce = 4.09726114 * 20366 err = 0.86727880 * 20366 totalSamplesSeen = 82028 learningRatePerSample = 0.00078125001 epochTime=3.60464||
**Example:** <a name="Speech/ExperimentalHtkmlfReader/QuickE2E"></a>Speech/ExperimentalHtkmlfReader/QuickE2E  
**Git Hash:** 571b092d60e131fd529081a5ed52af2dc815dc82  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.cpu.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/QuickE2E/baseline.windows.cpu.txt)|windows-cpu-|Finished Epoch[ 3 of 3]: [Training] CrossEntropyWithSoftmax = 1.88989258 * 20480 EvalErrorPrediction = 0.52172852 * 20480 totalSamplesSeen = 61440 learningRatePerSample = 9.7656251e-005 epochTime=1.37182||
|[baseline.windows.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/QuickE2E/baseline.windows.gpu.txt)|windows-gpu-|Finished Epoch[ 3 of 3]: [Training] CrossEntropyWithSoftmax = 1.87055817 * 20480 EvalErrorPrediction = 0.51860352 * 20480 totalSamplesSeen = 61440 learningRatePerSample = 9.7656251e-005 epochTime=0.577219||
|[baseline.cpu.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/QuickE2E/baseline.cpu.txt)|-cpu-|Finished Epoch[ 3 of 3]: [Training] CrossEntropyWithSoftmax = 1.91506481 * 20480 EvalErrorPrediction = 0.52836914 * 20480 totalSamplesSeen = 61440 learningRatePerSample = 9.7656251e-05 epochTime=1.41708||
|[baseline.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/QuickE2E/baseline.gpu.txt)|-gpu-|Finished Epoch[ 3 of 3]: [Training] CrossEntropyWithSoftmax = 1.87008057 * 20480 EvalErrorPrediction = 0.51840820 * 20480 totalSamplesSeen = 61440 learningRatePerSample = 9.7656251e-05 epochTime=0.255943||
**Example:** <a name="Speech/ExperimentalHtkmlfReader/SVD"></a>Speech/ExperimentalHtkmlfReader/SVD  
**Git Hash:** 571b092d60e131fd529081a5ed52af2dc815dc82  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.cpu.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/SVD/baseline.windows.cpu.txt)|windows-cpu-|Finished Epoch[ 2 of 2]: [Training] CrossEntropyWithSoftmax = 1.81863880 * 20480 EvalErrorPrediction = 0.50722656 * 20480 totalSamplesSeen = 40960 learningRatePerSample = 9.7656251e-005 epochTime=1.27411||
|[baseline.windows.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/SVD/baseline.windows.gpu.txt)|windows-gpu-|Finished Epoch[ 2 of 2]: [Training] CrossEntropyWithSoftmax = 1.79745216 * 20480 EvalErrorPrediction = 0.50405273 * 20480 totalSamplesSeen = 40960 learningRatePerSample = 9.7656251e-005 epochTime=0.252496||
|[baseline.cpu.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/SVD/baseline.cpu.txt)|-cpu-|Finished Epoch[ 2 of 2]: [Training] CrossEntropyWithSoftmax = 1.85000381 * 20480 EvalErrorPrediction = 0.51264648 * 20480 totalSamplesSeen = 40960 learningRatePerSample = 9.7656251e-05 epochTime=1.26397||
|[baseline.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/SVD/baseline.gpu.txt)|-gpu-|Finished Epoch[ 2 of 2]: [Training] CrossEntropyWithSoftmax = 1.80908890 * 20480 EvalErrorPrediction = 0.50483398 * 20480 totalSamplesSeen = 40960 learningRatePerSample = 9.7656251e-05 epochTime=0.073052||
**Example:** <a name="Speech/ExperimentalHtkmlfReader/TIMIT/AdaptLearnRate"></a>Speech/ExperimentalHtkmlfReader/TIMIT/AdaptLearnRate  
**Git Hash:** 163a49b07f300a0a2c74b074373431af0fc6959a  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/TIMIT/AdaptLearnRate/baseline.windows.txt)|windows--|Finished Epoch[25 of 25]: [Training] CrossEntropyWithSoftmax = 0.89024507 * 1124823 EvalErrorPrediction = 0.28983049 * 1124823 totalSamplesSeen = 28120575 learningRatePerSample = 9.5367432e-007 epochTime=19.3657|Final Results: Minibatch[1-957]: CrossEntropyWithSoftmax = 1.23338462 * 122487 perplexity = 3.43282873 EvalErrorPrediction = 0.38753500 * 12248|
|[baseline.linux.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/TIMIT/AdaptLearnRate/baseline.linux.txt)|linux--|Finished Epoch[22 of 25]: [Training] CrossEntropyWithSoftmax = 0.90656258 * 1124823 EvalErrorPrediction = 0.29544648 * 1124823 totalSamplesSeen = 24746106 learningRatePerSample = 1.8626451e-09 epochTime=13.4162|Final Results: Minibatch[1-957]: CrossEntropyWithSoftmax = 1.23369242 * 122487 perplexity = 3.43388551 EvalErrorPrediction = 0.38785340 * 12248|
**Example:** <a name="Speech/ExperimentalHtkmlfReader/TIMIT/CrossValidateSimpleNetwork"></a>Speech/ExperimentalHtkmlfReader/TIMIT/CrossValidateSimpleNetwork  
**Git Hash:** af96f7cce6c3c78a4f1e9315e061291c79360e12  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/TIMIT/CrossValidateSimpleNetwork/baseline.windows.txt)|windows--|Finished Epoch[25 of 25]: [Training] CrossEntropyWithSoftmax = 0.91771572 * 1124823 EvalErrorPrediction = 0.29838917 * 1124823 totalSamplesSeen = 28120575 learningRatePerSample = 7.8124998e-005 epochTime=6.70059|Final Results: Minibatch[1-3]: EvalErrorPrediction = 0.38708598 * 122487 CrossEntropyWithSoftmax = 1.23424823 * 122487 perplexity = 3.4357946|
|[baseline.linux.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/TIMIT/CrossValidateSimpleNetwork/baseline.linux.txt)|linux--|Finished Epoch[25 of 25]: [Training] CrossEntropyWithSoftmax = 0.91869993 * 1124823 EvalErrorPrediction = 0.29864165 * 1124823 totalSamplesSeen = 28120575 learningRatePerSample = 7.8124998e-05 epochTime=5.74558|Final Results: Minibatch[1-3]: EvalErrorPrediction = 0.38720844 * 122487 CrossEntropyWithSoftmax = 1.23379385 * 122487 perplexity = 3.4342338|
**Example:** <a name="Speech/ExperimentalHtkmlfReader/TIMIT/EvalSimpleNetwork"></a>Speech/ExperimentalHtkmlfReader/TIMIT/EvalSimpleNetwork  
**Git Hash:** af96f7cce6c3c78a4f1e9315e061291c79360e12  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/TIMIT/EvalSimpleNetwork/baseline.windows.txt)|windows--|Finished Epoch[25 of 25]: [Training] CrossEntropyWithSoftmax = 0.91771572 * 1124823 EvalErrorPrediction = 0.29838917 * 1124823 totalSamplesSeen = 28120575 learningRatePerSample = 7.8124998e-005 epochTime=6.71778|Final Results: Minibatch[1-3]: EvalErrorPrediction = 0.38678390 * 122487 CrossEntropyWithSoftmax = 1.23415428 * 122487 perplexity = 3.4354718|
|[baseline.linux.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/TIMIT/EvalSimpleNetwork/baseline.linux.txt)|linux--|Finished Epoch[25 of 25]: [Training] CrossEntropyWithSoftmax = 0.91869993 * 1124823 EvalErrorPrediction = 0.29864165 * 1124823 totalSamplesSeen = 28120575 learningRatePerSample = 7.8124998e-05 epochTime=5.68802|Final Results: Minibatch[1-3]: EvalErrorPrediction = 0.38657164 * 122487 CrossEntropyWithSoftmax = 1.23369680 * 122487 perplexity = 3.4339005|
**Example:** <a name="Speech/ExperimentalHtkmlfReader/TIMIT/TrainAutoEncoder"></a>Speech/ExperimentalHtkmlfReader/TIMIT/TrainAutoEncoder  
**Git Hash:** af96f7cce6c3c78a4f1e9315e061291c79360e12  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/TIMIT/TrainAutoEncoder/baseline.windows.txt)|windows--|Finished Epoch[25 of 25]: [Training] MeanSqErr.MSE = 32.12096125 * 1124823 totalSamplesSeen = 28120575 learningRatePerSample = 0.00039062501 epochTime=19.0651||
|[baseline.linux.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/TIMIT/TrainAutoEncoder/baseline.linux.txt)|linux--|Finished Epoch[25 of 25]: [Training] MeanSqErr.MSE = 34.21343625 * 1124823 totalSamplesSeen = 28120575 learningRatePerSample = 0.00039062501 epochTime=11.0518||
**Example:** <a name="Speech/ExperimentalHtkmlfReader/TIMIT/TrainLstm"></a>Speech/ExperimentalHtkmlfReader/TIMIT/TrainLstm  
**Git Hash:** af96f7cce6c3c78a4f1e9315e061291c79360e12  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/TIMIT/TrainLstm/baseline.windows.txt)|windows--|Finished Epoch[ 3 of 3]: [Training] cr = 1.50343554 * 1124823 Err = 0.45792805 * 1124823 totalSamplesSeen = 3374469 learningRatePerSample = 0.001 epochTime=220.201|Final Results: Minibatch[1-12249]: cr = 1.48507803 * 122487 perplexity = 4.41530993 Err = 0.45484011 * 12248|
|[baseline.linux.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/TIMIT/TrainLstm/baseline.linux.txt)|linux--|Finished Epoch[ 3 of 3]: [Training] cr = 1.50376604 * 1124823 Err = 0.45738218 * 1124823 totalSamplesSeen = 3374469 learningRatePerSample = 0.001 epochTime=188.026|Final Results: Minibatch[1-12249]: cr = 1.48441294 * 122487 perplexity = 4.41237430 Err = 0.45835068 * 12248|
**Example:** <a name="Speech/ExperimentalHtkmlfReader/TIMIT/TrainMultiInput"></a>Speech/ExperimentalHtkmlfReader/TIMIT/TrainMultiInput  
**Git Hash:** 5d37ac5cbb3d9ded5f959cd105a0355c3bcf8dba  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/TIMIT/TrainMultiInput/baseline.windows.txt)|windows--|Finished Epoch[25 of 25]: [Training] CE.SM = 0.90515724 * 1124823 FER = 0.29396003 * 1124823 totalSamplesSeen = 28120575 learningRatePerSample = 7.8124998e-005 epochTime=7.18345||
|[baseline.linux.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/TIMIT/TrainMultiInput/baseline.linux.txt)|linux--|Finished Epoch[25 of 25]: [Training] CE.SM = 0.90594798 * 1124823 FER = 0.29372532 * 1124823 totalSamplesSeen = 28120575 learningRatePerSample = 7.8124998e-05 epochTime=6.63859||
**Example:** <a name="Speech/ExperimentalHtkmlfReader/TIMIT/TrainMultiTask"></a>Speech/ExperimentalHtkmlfReader/TIMIT/TrainMultiTask  
**Git Hash:** af96f7cce6c3c78a4f1e9315e061291c79360e12  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/TIMIT/TrainMultiTask/baseline.windows.txt)|windows--|Finished Epoch[25 of 25]: [Training] ObjFcn.O = 1.19574646 * 1124823 CE1 = 1.00246428 * 1124823 FER1 = 0.32290947 * 1124823 CE2 = 1.96887777 * 1124823 FER2 = 0.78820134 * 1124823 totalSamplesSeen = 28120575 learningRatePerSample = 7.8124998e-005 epochTime=8.13539||
|[baseline.linux.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/TIMIT/TrainMultiTask/baseline.linux.txt)|linux--|Finished Epoch[25 of 25]: [Training] ObjFcn.O = 1.19638334 * 1124823 CE1 = 1.00316416 * 1124823 FER1 = 0.32311039 * 1124823 CE2 = 1.96925583 * 1124823 FER2 = 0.78940509 * 1124823 totalSamplesSeen = 28120575 learningRatePerSample = 7.8124998e-05 epochTime=5.63965||
**Example:** <a name="Speech/ExperimentalHtkmlfReader/TIMIT/TrainNdlNetwork"></a>Speech/ExperimentalHtkmlfReader/TIMIT/TrainNdlNetwork  
**Git Hash:** af96f7cce6c3c78a4f1e9315e061291c79360e12  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/TIMIT/TrainNdlNetwork/baseline.windows.txt)|windows--|Finished Epoch[25 of 25]: [Training] CE.SM = 0.91771572 * 1124823 Err = 0.29838917 * 1124823 totalSamplesSeen = 28120575 learningRatePerSample = 7.8124998e-005 epochTime=6.58274||
|[baseline.linux.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/TIMIT/TrainNdlNetwork/baseline.linux.txt)|linux--|Finished Epoch[25 of 25]: [Training] CE.SM = 0.91869993 * 1124823 Err = 0.29864165 * 1124823 totalSamplesSeen = 28120575 learningRatePerSample = 7.8124998e-05 epochTime=5.75938||
**Example:** <a name="Speech/ExperimentalHtkmlfReader/TIMIT/TrainSimpleNetwork"></a>Speech/ExperimentalHtkmlfReader/TIMIT/TrainSimpleNetwork  
**Git Hash:** af96f7cce6c3c78a4f1e9315e061291c79360e12  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/TIMIT/TrainSimpleNetwork/baseline.windows.txt)|windows--|Finished Epoch[25 of 25]: [Training] CrossEntropyWithSoftmax = 0.91771572 * 1124823 EvalErrorPrediction = 0.29838917 * 1124823 totalSamplesSeen = 28120575 learningRatePerSample = 7.8124998e-005 epochTime=6.6864||
|[baseline.linux.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/TIMIT/TrainSimpleNetwork/baseline.linux.txt)|linux--|Finished Epoch[25 of 25]: [Training] CrossEntropyWithSoftmax = 0.91869993 * 1124823 EvalErrorPrediction = 0.29864165 * 1124823 totalSamplesSeen = 28120575 learningRatePerSample = 7.8124998e-05 epochTime=5.7545||
**Example:** <a name="Speech/ExperimentalHtkmlfReader/TIMIT/TrainWithPreTrain"></a>Speech/ExperimentalHtkmlfReader/TIMIT/TrainWithPreTrain  
**Git Hash:** af96f7cce6c3c78a4f1e9315e061291c79360e12  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/TIMIT/TrainWithPreTrain/baseline.windows.txt)|windows--|Finished Epoch[25 of 25]: [Training] CE.SM = 0.87825818 * 1124823 Err = 0.28625304 * 1124823 totalSamplesSeen = 28120575 learningRatePerSample = 7.8124998e-005 epochTime=6.58182||
|[baseline.linux.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/TIMIT/TrainWithPreTrain/baseline.linux.txt)|linux--|Finished Epoch[25 of 25]: [Training] CE.SM = 0.88017981 * 1124823 Err = 0.28680690 * 1124823 totalSamplesSeen = 28120575 learningRatePerSample = 7.8124998e-05 epochTime=5.81099||
**Example:** <a name="Speech/ExperimentalHtkmlfReader/TIMIT/WriteBottleneck"></a>Speech/ExperimentalHtkmlfReader/TIMIT/WriteBottleneck  
**Git Hash:** af96f7cce6c3c78a4f1e9315e061291c79360e12  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/TIMIT/WriteBottleneck/baseline.windows.txt)|windows--|Finished Epoch[25 of 25]: [Training] MeanSqErr.MSE = 32.12096125 * 1124823 totalSamplesSeen = 28120575 learningRatePerSample = 0.00039062501 epochTime=18.6746||
|[baseline.linux.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/TIMIT/WriteBottleneck/baseline.linux.txt)|linux--|Finished Epoch[25 of 25]: [Training] MeanSqErr.MSE = 34.21343625 * 1124823 totalSamplesSeen = 28120575 learningRatePerSample = 0.00039062501 epochTime=10.8173||
**Example:** <a name="Speech/ExperimentalHtkmlfReader/TIMIT/WriteScaledLogLike"></a>Speech/ExperimentalHtkmlfReader/TIMIT/WriteScaledLogLike  
**Git Hash:** af96f7cce6c3c78a4f1e9315e061291c79360e12  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/TIMIT/WriteScaledLogLike/baseline.windows.txt)|windows--|Finished Epoch[25 of 25]: [Training] CrossEntropyWithSoftmax = 0.91771572 * 1124823 EvalErrorPrediction = 0.29838917 * 1124823 totalSamplesSeen = 28120575 learningRatePerSample = 7.8124998e-005 epochTime=8.93897||
|[baseline.linux.txt](../blob/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/TIMIT/WriteScaledLogLike/baseline.linux.txt)|linux--|Finished Epoch[25 of 25]: [Training] CrossEntropyWithSoftmax = 0.91869993 * 1124823 EvalErrorPrediction = 0.29864165 * 1124823 totalSamplesSeen = 28120575 learningRatePerSample = 7.8124998e-05 epochTime=5.77104||
**Example:** <a name="Speech/LSTM/FullUtterance"></a>Speech/LSTM/FullUtterance  
**Git Hash:** 571b092d60e131fd529081a5ed52af2dc815dc82  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.cpu.txt](../blob/master/Tests/EndToEndTests/Speech/LSTM/FullUtterance/baseline.windows.cpu.txt)|windows-cpu-|Finished Epoch[ 2 of 2]: [Training] ce = 4.25928816 * 2888 err = 0.87673130 * 2888 totalSamplesSeen = 5492 learningRatePerSample = 0.025 epochTime=53.5858||
|[baseline.windows.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/LSTM/FullUtterance/baseline.windows.gpu.txt)|windows-gpu-|Finished Epoch[ 2 of 2]: [Training] ce = 4.25928884 * 2888 err = 0.87673130 * 2888 totalSamplesSeen = 5492 learningRatePerSample = 0.025 epochTime=12.949||
|[baseline.cpu.txt](../blob/master/Tests/EndToEndTests/Speech/LSTM/FullUtterance/baseline.cpu.txt)|-cpu-|Finished Epoch[ 2 of 2]: [Training] ce = 4.15904287 * 2898 err = 0.89682540 * 2898 totalSamplesSeen = 5594 learningRatePerSample = 0.025 epochTime=9.78724||
|[baseline.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/LSTM/FullUtterance/baseline.gpu.txt)|-gpu-|Finished Epoch[ 2 of 2]: [Training] ce = 4.15904355 * 2898 err = 0.89682540 * 2898 totalSamplesSeen = 5594 learningRatePerSample = 0.025 epochTime=4.78284||
**Example:** <a name="Speech/LSTM/Truncated"></a>Speech/LSTM/Truncated  
**Git Hash:** 571b092d60e131fd529081a5ed52af2dc815dc82  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.cpu.txt](../blob/master/Tests/EndToEndTests/Speech/LSTM/Truncated/baseline.windows.cpu.txt)|windows-cpu-|Finished Epoch[ 4 of 4]: [Training] ce = 4.10103630 * 20474 err = 0.86705089 * 20474 totalSamplesSeen = 82028 learningRatePerSample = 0.00078125001 epochTime=48.0242||
|[baseline.windows.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/LSTM/Truncated/baseline.windows.gpu.txt)|windows-gpu-|Finished Epoch[ 4 of 4]: [Training] ce = 4.10103630 * 20474 err = 0.86705089 * 20474 totalSamplesSeen = 82028 learningRatePerSample = 0.00078125001 epochTime=7.88547||
|[baseline.cpu.txt](../blob/master/Tests/EndToEndTests/Speech/LSTM/Truncated/baseline.cpu.txt)|-cpu-|Finished Epoch[ 4 of 4]: [Training] ce = 4.09726114 * 20366 err = 0.86727880 * 20366 totalSamplesSeen = 82028 learningRatePerSample = 0.00078125001 epochTime=42.9924||
|[baseline.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/LSTM/Truncated/baseline.gpu.txt)|-gpu-|Finished Epoch[ 4 of 4]: [Training] ce = 4.09726114 * 20366 err = 0.86727880 * 20366 totalSamplesSeen = 82028 learningRatePerSample = 0.00078125001 epochTime=3.60464||
**Example:** <a name="Speech/LSTM/Truncated-Kaldi"></a>Speech/LSTM/Truncated-Kaldi  
**Git Hash:** 571b092d60e131fd529081a5ed52af2dc815dc82  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.cpu.txt](../blob/master/Tests/EndToEndTests/Speech/LSTM/Truncated-Kaldi/baseline.cpu.txt)|-cpu-|Finished Epoch[ 4 of 4]: [Training] cr = 4.09726114 * 20366 Err = 0.86727880 * 20366 totalSamplesSeen = 82028 learningRatePerSample = 0.00078125001 epochTime=33.7124||
|[baseline.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/LSTM/Truncated-Kaldi/baseline.gpu.txt)|-gpu-|Finished Epoch[ 4 of 4]: [Training] cr = 4.09726114 * 20366 Err = 0.86727880 * 20366 totalSamplesSeen = 82028 learningRatePerSample = 0.00078125001 epochTime=3.82117||
**Example:** <a name="Speech/QuickE2E"></a>Speech/QuickE2E  
**Git Hash:** 571b092d60e131fd529081a5ed52af2dc815dc82  
**CPU:** Name: Intel(R) Xeon(R) CPU W3530 @ 2.80GHz. Cores: 4. Hardware threads: 4. Memory: 12580388 kB  
**GPU:** Name: Quadro 600. Memory: 1024 MiB. Device ID: 0. Compute Capability: 2.1. CUDA cores: 96. Device ID: 1. Compute Capability: 3.1. CUDA cores: 384  

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.cpu.txt](../blob/master/Tests/EndToEndTests/Speech/QuickE2E/baseline.windows.cpu.txt)|windows-cpu-|Finished Epoch[ 3 of 3]: [Training] CrossEntropyWithSoftmax = 1.88989258 * 20480 EvalErrorPrediction = 0.52172852 * 20480 totalSamplesSeen = 61440 learningRatePerSample = 9.7656251e-005 epochTime=1.37182||
|[baseline.windows.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/QuickE2E/baseline.windows.gpu.txt)|windows-gpu-|Finished Epoch[ 3 of 3]: [Training] CrossEntropyWithSoftmax = 1.87055817 * 20480 EvalErrorPrediction = 0.51860352 * 20480 totalSamplesSeen = 61440 learningRatePerSample = 9.7656251e-005 epochTime=0.577219||
|[baseline.cpu.txt](../blob/master/Tests/EndToEndTests/Speech/QuickE2E/baseline.cpu.txt)|-cpu-|Finished Epoch[ 3 of 3]: [Training] CrossEntropyWithSoftmax = 1.91506481 * 20480 EvalErrorPrediction = 0.52836914 * 20480 totalSamplesSeen = 61440 learningRatePerSample = 9.7656251e-05 epochTime=1.41708||
|[baseline.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/QuickE2E/baseline.gpu.txt)|-gpu-|Finished Epoch[ 3 of 3]: [Training] CrossEntropyWithSoftmax = 1.87008057 * 20480 EvalErrorPrediction = 0.51840820 * 20480 totalSamplesSeen = 61440 learningRatePerSample = 9.7656251e-05 epochTime=0.255943||
**Example:** <a name="Speech/SVD"></a>Speech/SVD  
**Git Hash:** 571b092d60e131fd529081a5ed52af2dc815dc82  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.cpu.txt](../blob/master/Tests/EndToEndTests/Speech/SVD/baseline.windows.cpu.txt)|windows-cpu-|Finished Epoch[ 2 of 2]: [Training] CrossEntropyWithSoftmax = 1.81863880 * 20480 EvalErrorPrediction = 0.50722656 * 20480 totalSamplesSeen = 40960 learningRatePerSample = 9.7656251e-005 epochTime=1.27411||
|[baseline.windows.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/SVD/baseline.windows.gpu.txt)|windows-gpu-|Finished Epoch[ 2 of 2]: [Training] CrossEntropyWithSoftmax = 1.79745216 * 20480 EvalErrorPrediction = 0.50405273 * 20480 totalSamplesSeen = 40960 learningRatePerSample = 9.7656251e-005 epochTime=0.252496||
|[baseline.cpu.txt](../blob/master/Tests/EndToEndTests/Speech/SVD/baseline.cpu.txt)|-cpu-|Finished Epoch[ 2 of 2]: [Training] CrossEntropyWithSoftmax = 1.85000381 * 20480 EvalErrorPrediction = 0.51264648 * 20480 totalSamplesSeen = 40960 learningRatePerSample = 9.7656251e-05 epochTime=1.26397||
|[baseline.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/SVD/baseline.gpu.txt)|-gpu-|Finished Epoch[ 2 of 2]: [Training] CrossEntropyWithSoftmax = 1.80908890 * 20480 EvalErrorPrediction = 0.50483398 * 20480 totalSamplesSeen = 40960 learningRatePerSample = 9.7656251e-05 epochTime=0.073052||
**Example:** <a name="Speech/Simple"></a>Speech/Simple  
**Git Hash:** 571b092d60e131fd529081a5ed52af2dc815dc82  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.cpu.txt](../blob/master/Tests/EndToEndTests/Speech/Simple/baseline.windows.cpu.txt)|windows-cpu-|Finished Epoch[50 of 50]: [Training] CrossEntropyWithSoftmax = 0.15362316 * 10000 EvalErrorPrediction = 0.07550000 * 10000 totalSamplesSeen = 500000 learningRatePerSample = 0.1 epochTime=0.14858||
|[baseline.windows.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/Simple/baseline.windows.gpu.txt)|windows-gpu-|Finished Epoch[50 of 50]: [Training] CrossEntropyWithSoftmax = 0.15902852 * 10000 EvalErrorPrediction = 0.07430000 * 10000 totalSamplesSeen = 500000 learningRatePerSample = 0.1 epochTime=0.35677||
|[baseline.linux.cpu.txt](../blob/master/Tests/EndToEndTests/Speech/Simple/baseline.linux.cpu.txt)|linux-cpu-|Finished Epoch[50 of 50]: [Training] CrossEntropyWithSoftmax = 0.15772704 * 10000 EvalErrorPrediction = 0.07490000 * 10000 totalSamplesSeen = 500000 learningRatePerSample = 0.1 epochTime=0.615706||
|[baseline.linux.gpu.txt](../blob/master/Tests/EndToEndTests/Speech/Simple/baseline.linux.gpu.txt)|linux-gpu-|Finished Epoch[50 of 50]: [Training] CrossEntropyWithSoftmax = 0.15954733 * 10000 EvalErrorPrediction = 0.07370000 * 10000 totalSamplesSeen = 500000 learningRatePerSample = 0.1 epochTime=0.170009||
**Example:** <a name="Text/SLU"></a>Text/SLU  
**Git Hash:** 571b092d60e131fd529081a5ed52af2dc815dc82  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.cpu.txt](../blob/master/Tests/EndToEndTests/Text/SLU/baseline.windows.cpu.txt)|windows-cpu-|Finished Epoch[ 3 of 3]: [Training] ce = 2.99693329 * 81 err = 2.99693329 * 81 totalSamplesSeen = 243 learningRatePerSample = 0.1 epochTime=0.131718|Final Results: Minibatch[1-51]: ce = 2.27111876 * 81 perplexity = 9.69023576 err = 2.27111876 * 81 perplexity = 9.6902357|
|[baseline.windows.gpu.txt](../blob/master/Tests/EndToEndTests/Text/SLU/baseline.windows.gpu.txt)|windows-gpu-|Finished Epoch[ 3 of 3]: [Training] ce = 2.82809840 * 81 err = 2.82809840 * 81 totalSamplesSeen = 243 learningRatePerSample = 0.1 epochTime=0.117746|Final Results: Minibatch[1-51]: ce = 2.20553143 * 81 perplexity = 9.07507308 err = 2.20553143 * 81 perplexity = 9.0750730|
|[baseline.linux.cpu.txt](../blob/master/Tests/EndToEndTests/Text/SLU/baseline.linux.cpu.txt)|linux-cpu-|Finished Epoch[ 3 of 3]: [Training] ce = 2.60660750 * 81 err = 2.60660750 * 81 totalSamplesSeen = 243 learningRatePerSample = 0.1 epochTime=0.108873|Final Results: Minibatch[1-51]: ce = 2.26070442 * 81 perplexity = 9.58984210 err = 2.26070442 * 81 perplexity = 9.5898421|
|[baseline.linux.gpu.txt](../blob/master/Tests/EndToEndTests/Text/SLU/baseline.linux.gpu.txt)|linux-gpu-|Finished Epoch[ 3 of 3]: [Training] ce = 2.82809840 * 81 err = 2.82809840 * 81 totalSamplesSeen = 243 learningRatePerSample = 0.1 epochTime=0.120758|Final Results: Minibatch[1-51]: ce = 2.20553143 * 81 perplexity = 9.07507308 err = 2.20553143 * 81 perplexity = 9.0750730|
**Example:** <a name="Text/SequenceClassification"></a>Text/SequenceClassification  
**Git Hash:** 571b092d60e131fd529081a5ed52af2dc815dc82  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.cpu.txt](../blob/master/Tests/EndToEndTests/Text/SequenceClassification/baseline.windows.cpu.txt)|windows-cpu-|Finished Epoch[ 5 of 5]: [Training] ce = 1.33148531 * 1247 err = 0.44667201 * 1247 totalSamplesSeen = 6235 learningRatePerSample = 0.00050000002 epochTime=0.306624||
|[baseline.windows.gpu.txt](../blob/master/Tests/EndToEndTests/Text/SequenceClassification/baseline.windows.gpu.txt)|windows-gpu-|Finished Epoch[ 5 of 5]: [Training] ce = 1.33148531 * 1247 err = 0.44667201 * 1247 totalSamplesSeen = 6235 learningRatePerSample = 0.00050000002 epochTime=1.16092||
|[baseline.linux.cpu.txt](../blob/master/Tests/EndToEndTests/Text/SequenceClassification/baseline.linux.cpu.txt)|linux-cpu-|Finished Epoch[ 5 of 5]: [Training] ce = 1.33139241 * 1247 err = 0.44667201 * 1247 totalSamplesSeen = 6235 learningRatePerSample = 0.00050000002 epochTime=0.694169||
|[baseline.linux.gpu.txt](../blob/master/Tests/EndToEndTests/Text/SequenceClassification/baseline.linux.gpu.txt)|linux-gpu-|Finished Epoch[ 5 of 5]: [Training] ce = 1.33139231 * 1247 err = 0.44667201 * 1247 totalSamplesSeen = 6235 learningRatePerSample = 0.00050000002 epochTime=0.484225||
**Example:** <a name="Text/SparseDSSM"></a>Text/SparseDSSM  
**Git Hash:** 571b092d60e131fd529081a5ed52af2dc815dc82  
**CPU:**   
**GPU:**   

|Log file |OS - Device - Flavor | Train Result | Test Result|
|---|---|---|---|
|[baseline.windows.cpu.txt](../blob/master/Tests/EndToEndTests/Text/SparseDSSM/baseline.windows.cpu.txt)|windows-cpu-|Finished Epoch[ 3 of 3]: [Training] ce = 1.89311328 * 102399 totalSamplesSeen = 307197 learningRatePerSample = 9.9999997e-005 epochTime=55.8012|Final Results: Minibatch[1-26]: ce = 1.82106098 * 102399 perplexity = 6.1784101|
|[baseline.windows.gpu.txt](../blob/master/Tests/EndToEndTests/Text/SparseDSSM/baseline.windows.gpu.txt)|windows-gpu-|Finished Epoch[ 3 of 3]: [Training] ce = 1.88974292 * 102399 totalSamplesSeen = 307197 learningRatePerSample = 9.9999997e-005 epochTime=17.5882|Final Results: Minibatch[1-26]: ce = 1.81846899 * 102399 perplexity = 6.1624164|
|[baseline.cpu.txt](../blob/master/Tests/EndToEndTests/Text/SparseDSSM/baseline.cpu.txt)|-cpu-|Finished Epoch[ 3 of 3]: [Training] ce = 1.76047450 * 102399 totalSamplesSeen = 307197 learningRatePerSample = 9.9999997e-05 epochTime=12.6382|Final Results: Minibatch[1-26]: ce = 1.70737100 * 102399 perplexity = 5.5144449|
|[baseline.gpu.txt](../blob/master/Tests/EndToEndTests/Text/SparseDSSM/baseline.gpu.txt)|-gpu-|Finished Epoch[ 3 of 3]: [Training] ce = 1.88974292 * 102399 totalSamplesSeen = 307197 learningRatePerSample = 9.9999997e-05 epochTime=5.87163|Final Results: Minibatch[1-26]: ce = 1.81846898 * 102399 perplexity = 6.1624164|

