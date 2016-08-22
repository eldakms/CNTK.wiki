The behavior of the SGD algorithm (Stochastic Gradient Descent Learner) is controlled by the SGD block of the options. When an option is omitted the default value is assumed. We provide a concise example first and list all parameters and options below.

    SGD = [
        modelPath = "$ModelDir$/myModel.dnn"
        epochSize = 60000
        minibatchSize = 32
        learningRatesPerMB = 0.1
        maxEpochs = 30
    ]

As usual, parameters that are not explicitly specified are left to the default values. The SGD block has the following parameters:

## Training process control
* `modelPath`: the full path to save the final model. Must be provided and points to a valid file name.

* `trainCriterionNodeName`: the name of the training criterion node. If not provided the default training criterion node in the network will be used.

* `evalCriterionNodeName`: the name of the evaluation criterion node. If not provided the default evaluation criterion node in the network will be used.

* `epochSize`: epoch size, i.e., the number of samples (tensors along a dynamic axis) in each epoch. Often it is the dataset size, but can also be different. An intermediate model and other check point information is saved for each epoch. When set to 0 the whole
dataset size is used.

* `keepCheckPointFiles`: whether you want to keep the check point file after a new epoch starts. Valid values are `true` and `false` (default).

* `maxEpochs`: maximum number of epochs to run.

* `minibatchSize`: minibatch size for each epoch, given in *samples* (tensors along a dynamic axis). Default value is `256`. Can use syntax such as 128*2:1024 which means using minibatch size 128 for 2 epochs and then 1024 for the rest. If several inputs are given, tensors are added to the current minibatch until one of the inputs exceeds the minibatchSize.

* `dropoutRate`: dropout rate during the training procedure. Default is `0.0`. Can use syntax such as 0.5*10:0.2 which means using dropout rate 0.5 for 10 epochs and then 0.2 for the rest.

* `maxTempMemSizeInSamplesForCNN`: maximum temporary memory used (in number of samples) when packaging and unpackaging input features. Default is 0, which means using any value as needed. Useful to control the memory foot print esp. when run under GPU.

## Learning rate and momentum control

* `learningRatesPerMB`: learning rates per minibatch. Useful when you want to use the same learning rate while the minibatch size is changed. Can use syntax such as 0.8*10:0.2 which means using the learning rate 0.8 for 10 epochs and then 0.2 for the rest. `learningRatesPerMB` may be missing, for example, when `learningRatesPerSample` is provided or the automatic learning rate determination algorithm is used.

* `learningRatesPerSample`: learning rates per sample. Useful when you want to keep the learning rates per sample constant, i.e., automatically increases effective learning rate for the minibatch when the minibatch size is increased. Can use syntax such as 0.008*10:0.002 which means using the learning rate 0.008 for 10 epochs and then 0.002 for the rest. `learningRatesPerSample` may be missing, for example, when `learningRatesPerMB` is provided or the automatic learning rate determination algorithm is used.

* `minLearningRatePerSample`: minimum learning rate per sample. When the learning rate per sample is smaller than this value the training process will terminate. This is often used to control early stopping when automatic learning rate adjustment is enabled. Default is 1e-9.

* `momentumPerMB`: momentum per minibatch. Default is 0.9. Can use syntax such as 0.1*2:0.9 which means using momentum 0.1 for 2 epochs and then 0.9 for the rest.

* `momentumPerSample`: momentum per sample. Useful when you want to keep the momentum per sample constant, i.e., automatically scales effective momentum for the minibatch when the minibatch size is changed. Can use syntax such as 0.9996*10:0.998 which means using the per sample momentum 0.9996 for 10 epochs and then 0.998 for the rest. `momentumPerSample` may be missing, for example, when `momentumPerMB` is provided.

* `autoAdjust`: contains the information related to the automatic learning rate control. Default value is empty (“”) which means no automatic learning rate control. Inside the block, there can be following values:
  * `autoAdjustLR`: the automatic learning rate adjustment algorithm to use. Valid values are `None` (default, don’t auto adjust learning rate), `AdjustAfterEpoch` (check the training criterion after each epoch using the development set of the training set and decide whether to adjust the learning rate), and `SearchBeforeEpoch` (search the learning rate based on a small portion of the training set before each epoch starts).

  * When used in the `AdjustAfterEpoch` mode:
    * `reduceLearnRateIfImproveLessThan`: reduce the learning rate if the improvement is less than this value. Default is `0`.
    * `learnRateDecreaseFactor`: the learning rate decrease factor. Default value is `0.618`.
    * `increaseLearnRateIfImproveMoreThan`: increase the learning rate if the improvement is larger than this value. Default value is `1#INF` (infinity) which means never increase.
    * `learnRateIncreaseFactor`: the learning rate increase factor. Default value is `1.382`.
    * `loadBestModel`: weather to load the best model if the current model decreases the performance. Valid values are `true` (default) and `false`.
    * `learnRateAdjustInterval`: determine the frequency of applying the learning rate adjustment check. Default is `1` epoch. If this value is set to a value larger than 1 the learning rate adjustment will be based on the average criterion computed from the last `learnRateAdjustInterval` epochs.
    * `useEvalCriterionControlLR`: use evaluation criterion instead of the training criterion to control the learning rate. By default it's false.

  * When used in the `SearchBeforeEpoch` mode.
    * `numMiniBatch4LRSearch`: the number of minibatches used to search the learning rate. Default value is `500`. It’s typically set to 10-20% of the total minibatches in an epoch.
    * `numPrevLearnRate`: number of previous learning rates used as a hint to the search range. Default value is `5`.
    * `numBestSearchEpoch`: number of epochs in which we use the best learning rate instead of the sufficient learning rate . Default value is `1`.

  * When used in the 'AdaptiveMinibatchSizing' mode.
    * `numMiniBatch4LRSearch`: the number of minibatches used to search the minibatch size when in adaptive minibatch size mode. Default value is `500`. It’s typically set to 10-20% of the total minibatches in an epoch this is shared with the search for learning rate in `SearchBeforeEpoch` mode.
    * `autoAdjustMinibatch`: enable or disable whether minibatch size is adaptively adjusted. Default value is `false`. Adapative minibatch sizing will begin on epochs starting after user minbatch sizes expcitily specified are complete. For example if the user specifed minibatchSize=256:1024, then 256 and 1024 are used in the first 2 Epochs and adaptive minibatch sizing is used afterwards.
    * `minibatchSizeTuningFrequency`: The number of epochs to skip, on a periodic basis, before dynamically adjusting the minibatch size. Default value is `1`.
    * `minibatchSizeTuningMax`: The maximum size allowed for an adaptively adjusted minibatch size. Default value is `1048576`.

## Gradient control

* `gradientClippingWithTruncation`: whether to use the truncation based gradient clipping to control gradient explosion. Valid values are `true` (default) and `false`. If it is false the norm based clipping will be used instead which is more expensive.

* `clippingThresholdPerSample`: the clipping threshold for each sample. Default value is `1#INF` which means infinity (i.e., clipping is turned off).

* `L2RegWeight`: the L2 regularization weight. Default is `0`.

* `L1RegWeight`: the L1 regularization weight. Default is `0`.

* `gradUpdateType`: gradient update type. Valid values are `None` (default, no special treatment to the gradient), `AdaGrad`, and `RmsProp`. 
  * When `gradUpdateType` equals to `AdaGrad` or `RmsProp`, you can control the behavior of the gradient update using following parameters:
    * `normWithAveMultiplier`: normalize the gradient with the average multipliers applied to the gradients by the AdaGrad/RmsProp algorithm. Default is `true` (default). 
  * When `gradUpdateType` equals to `RmsProp`, you can control the behavior of the gradient update using following parameters:
    * `rms_wgt_inc`: multiplicative increment of the learning rate scale. Default is `1.2`.
    * `rms_wgt_dec`: multiplicative decrement of the learning rate scale. Default is `0.75`.
    * `rms_wgt_max`: maximum learning rate scale allowed. A value closer to 1 makes the learning rate adjustment more stable but slower. Default is `10`.
    * `rms_wgt_min`: minimum learning rate scale allowed. A value closer to 1 makes the learning rate adjustment more stable but slower. Default is `0.1`.
    * `rms_gamma`: smoothing factor used to estimate the moving average of the variance. The smaller the value, the quicker it forgets the past information. Default is `0.99`.

* `gaussianNoiseInjectStd`: the standard deviation of the Gaussian noise added when using the `AdaGrad` approach. Default is `0`.

## Adaptation
Only KL divergence regularization is directly supported. Other adaptation techniques can be easily implemented by adding computation nodes to the network using the model editing language (MEL). 
* `adaptationRegType`: adaptation regularization type. Valid values are `None` (default) and `KL` (for KL divergence based regularization).

* `adaptationRegWeight`: adaptation regularization weight. Default value is `0`.

## Information display
* `traceLevel`: trace level to decide what information to print out in the stderr. Valid values are `0` (default) and `1`.

* `numMBsToShowResult`: display training statistics after how many minibatches. Default is `10`.

## Gradient Check
* `gradientCheck`: determines whether to use the gradient checker. The default value is `false`. When using the gradient checker you need to use a minibatch size that is larger than the sequence length for RNNs due to the truncated backpropagation through time (BPTT) algorithm used to train RNNs, and a smaller learning rate to prevent numerical issues caused by divergence. In addition, precision should be set to double.

