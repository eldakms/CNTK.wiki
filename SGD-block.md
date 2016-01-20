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
* `epochSize`: epoch size, i.e., the number of samples in each epoch. Often it is the dataset size, but can also be different. An intermediate model and other check point information is saved for each epoch. When set to 0 the whole
dataset size is used.
* `keepCheckPointFiles`: whether you want to keep the check point file after a new epoch starts. Valid values are `true` and `false` (default).
* `maxEpochs`: maximum number of epochs to run.
* `minibatchSize`: minibatch size for each epoch. Default value is `256`. Can use syntax such as 128*2:1024 which means using minibatch size 128 for 2 epochs and then 1024 for the rest.
* `dropoutRate`: dropout rate during the training procedure. Default is `0.0`. Can use syntax such as 0.5*10:0.2 which means using dropout rate 0.5 for 10 epochs and then 0.2 for the rest.
* `maxTempMemSizeInSamplesForCNN`: maximum temporary memory used (in number of samples) when packaging and unpackaging input features. Default is 0, which means using any value as needed. Useful to control the memory foot print esp. when run under GPU.

