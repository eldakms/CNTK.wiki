CNTK allows models to be edited after the fact. This is done by creating a new model while cloning (parts of) an existing model with modifications applied. For this, CNTK provides three basic functions:

* `BS.Network.Load()` to load an existing model
* [`BS.Network.CloneFunction()`](./CloneFunction) to extract a section of an existing model for reuse
* `BS.Network.Edit()` to clone a model with node-by-node modifications applied

The editing operation is not a separate step. Rather, a command that should work off a modified model would not specify a `modelPath` to load the model from, but rather a `BrainScriptNetworkBuilder` section that loads the model inside and constructs a new model off the loaded one.
