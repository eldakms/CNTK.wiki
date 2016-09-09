# Post Batch Normalization Statistics

Post batch normalization statistics (PBN) is the CNTK version of how to evaluate the population mean and variance of Batch Normalization which could be used in inference [Original Paper](https://arxiv.org/pdf/1502.03167v3.pdf).

## Why needs PBN?
Although the running statistics of mean and variance, in training, could be used in evaluate or test, there are two factor impacting the statistics accuracy:


## Flow

PBN is called after all other parameters are frozen, normally after the training.

