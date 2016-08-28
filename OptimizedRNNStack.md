Implements the optimized CuDNN5 RNN stack of one or more recurrent network layers.

    OptimizedRNNStack (weights, input,
                       hiddenDims, numLayers = 1,
                       bidirectional = false,
                       recurrentOp='lstm')

### Parameters

* `weights`: one weight matrix containing all model parameters as a single matrix. Use [dimension inference](./Parameters-And-Constants#automatic-dimension-inference).
* `input`: data to apply the stack of one or more recurrent networks to. Must be a sequence.
* `hiddenDims`: dimension of the hidden state in each layer and, if bidirectional, of each of the two directions
* `numLayers` (default: 1): number of layers
* `bidirectional` (default: false): if true, the model is bidirectional
* `recurrentOp` (default: `lstm`): select the RNN type. Allowed values: `lstm`, `gru`, `rnnTanh`, `rnnReLU`

###