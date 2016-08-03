(thanks to @zpbappi, [Issue #672](https://github.com/Microsoft/CNTK/issues/672))

Consider you train a deep auto-encoder, which is symmetric around the bottleneck ("input --> network --> input" model). Now you would like to use the first half of the network as a constant feature extractor.

To achieve this, define the new network that should use the feature extraction, and use the `BS.Network.Load()` and [`BS.Network.CloneFunction()`](./BS-CloneFunction) operations to incorporate a read-only clone of the pre-trained network as part of the new network. The following shows an example:

    # extract a clone of the pre-trained model into a BrainScript
    # function that can then be used as a feature extractor.
    # Your pre-trained model is expected to have two nodes named 'input' and 'feat'.
    featExtNetwork = BS.Network.Load ("YOUR_TRAINED_FE_MODEL")
    featExt = BS.Network.CloneFunction (
                  featExtNetwork.input,    # input node that FE model read data from
                  featExtNetwork.feat,     # output node in FE model that holds the desired features
                  parameters="constant")   # says to freeze that part of the network

    # define your actual model that is meant to consume the features
    # This example maps features to logits with one hidden layer.
    model (features) = [
        W_hid = ... ; b_hid = ... ; W_out = ... ; b_out = ...
        h = Sigmoid (W_hid * features + b_hid) # whatever your hidden layer looks like
        z = W_out * h + b_out
    ].z

    # define your new network, using featExt() like any old BrainScript function. E.g.
    input = Input (...)
    z = model (featExt (input))
    ce = CrossEntropyWithSoftmax (labels, z)
    featureNodes = (input)
    labelNodes = (labels)
    criterionNodes = (ce)

A key parameter is `parameters="constant"`, which will lock all learnable parameters (setting `learningRateMultiplier=0`) inside so that they won't get updated during further training. It also locks potentially used `BatchNormalization()` operations by placing them into inference mode.
