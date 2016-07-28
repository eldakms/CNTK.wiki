CNTK allows models to be edited after the fact. This is done by creating a new model while cloning (parts of) an existing model with modifications applied. For this, CNTK provides three basic functions:

* `BS.Network.Load(pathName)` to load an existing model
* [`BS.Network.CloneFunction()`](./CloneFunction) to extract a section of an existing model for reuse
* `BS.Network.Edit()` to clone a model with node-by-node modifications applied



