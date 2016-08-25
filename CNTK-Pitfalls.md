This page collects some of the most frequent pitfalls users encounter.

# Evaluating CNTK
### Out of Memory
**Although the model was trained with a larger set than the evaluation set, CNTK runs out of memory during evaluation.**

Training the model usually has a `minibatchSize` property set in its CNTK configuration file. When evaluating the model using CNTK.exe, ensure that the `minibatchSize` is appropriate. To quickly determine if this property is causing the issue, set the property to a low value (e.g. `minibatchSize=2`) in the configuration file for the evaluation command. (cf. Issue #468) 
### Evaluating a model returns the same values, regardless of input
**Even though the input is different, the trained model is producing the same output**

There is a bug in ACML with regards to some Intel chips.
We removed ACML from the CNTK build and will not support it any further. If you are still using an older version of CNTK which is using ACML, we strongly recommend switching to a CNTK version linked against MKL.
If you want to continue using ACML, add `ACML_FMA=0` to the system's environment variables to remove this issue. (cf. Issues #465, #506, #519). If the issue still remains you can also try different learning rates (try 0.1, 0.01, 0.001, ... for example), in some cases smaller learning rates are the key
