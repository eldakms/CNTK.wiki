##Overview
CNTK gains some of its performance while training models by using MiniBatches during training.
For evaluation, it is also possible to batch the input and obtain a batched output.
In order to use CNTK's programmatic evaluation library (EvalDLL and its .Net wrapper EvalWrapper), it is necessary to flatten (or vectorized) the input prior to evaluation. Additionally, the output is provided also in a vectorized form.
When batching the input, it is a simple manner of concatenating the inputs into another vector prior to evaluation. Similarly, the output must have enough allocated space to hold the batched output.

##Example
Assuming a simple network with a Times operator acting on a constant and a scalar input:

**Work in progress**

