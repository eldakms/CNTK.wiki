CNTK allows models to be edited after the fact. This is done by creating a new model while cloning (parts of) an existing model with modifications applied. For this, CNTK provides three basic functions:

* `BS.Network.Load()` to load an existing model
* [`BS.Network.CloneFunction()`](./CloneFunction) to extract a section of an existing model for reuse
* `BS.Network.Edit()` to clone a model with node-by-node modifications applied

The editing operation is not a separate step. Rather, a command that should work off a modified model would not specify a `modelPath` to load the model from, but rather a `BrainScriptNetworkBuilder` section that loads the model inside and constructs a new model off the loaded one.

#### Using a pre-trained model

The following is an example of using a pre-trained model (from file `"./featext.dnn"`) as a feature extractor:

    BrainScriptNetworkBuilder = [
        # STEP 1: load existing model
        featExtNetwork = BS.Network.Load ("./featext.dnn")

        # STEP 2: extract a read-only section that is the feature extractor function
        featExt = BS.Network.CloneFunction (
                      featExtNetwork.input,    # input node that AE model read data from
                      featExtNetwork.feat,     # output node in AE model that holds the desired features
                      parameters="constant")   # says to freeze that part of the network

        # STEP 3: define the part of your network that uses the feature extractor
        # from the loaded model, which above we isolated into featExt().
        # featExt() can be used like any old BrainScript function.
        input = Input (...)
        features = featExt (input)  # this will instantiate a clone of the above network

        # STEP 4: and add the remaining bits of the network in BrainScript, e.g.
        h = Sigmoid (W_hid * features + b_hid) # whatever your hidden layer looks like
        z = W_out * h + b_out
        ce = CrossEntropyWithSoftmax (labels, z)
        criterionNodes = (ce)
    ]

STEP 1 uses `Load()` to load the network into a BrainScript variable. The network behaves like a BrainScript record, where all top-level nodes (all nodes that do not contain a `.` or `[` in their node names) are accessible through record syntax. A new network can reference any node in a loaded network. In this example, the loaded network contains a node `feat` which is the desired feature computed from another node called `input`. Both nodes can be accessed from BrainScript through dot syntax, e.g. `featExtNetwork.input`.

STEP 2 uses `CloneFunction()` to clone the feature-extraction related section from the loaded network, which is the sub-graph that connects `featExtNetwork.input` to `featExtNetwork.feat`. Since we specified `parameters="constant"`, all parameters that `featExtNetwork.feat` depends on are also cloned and made read-only.

In STEP 3 and 4, the new network is defined. This is done like any other BrainScript model, only that now we can use the `featExt()` function in doing so.