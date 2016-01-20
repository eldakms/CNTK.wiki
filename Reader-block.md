The reader block is used for all types of readers and the `readerType`  parameter determines which reader to use. Each reader implements the same IDataReader interface. Many parameters in the reader block are shared across different types of readers. Some are specific to a particular reader. A simple reader block using the UCIFastReader could look like this:

    reader = [
        readerType = "UCIFastReader"
        file = "$DataDir$/mnist_train.txt"
        features = [
            dim = 784
            start = 1
        ]
        labels = [
            dim = 1
            start = 0
            labelDim = 10
            labelMappingFile = "$DataDir$/mnistlabels.txt"
        ]
    ]

You can explore different reader settings in the configurations of the [[Examples]]. For details regarding specific readers see the corresponding wiki pages:

* [[UCI Fast Reader]]
* [[HTKMLF Reader]]
* [[LM sequence reader]]
* [[LU sequence reader]]

