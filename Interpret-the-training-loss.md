I am curious about how CNTK calculates the training loss (as highlighted) after an epoch is finished. Does the final model go through the whole training set to get the value, or it simply averages miniBatch training losses produced by the updating models during the epoch?   

```
Finished Epoch[ 1 of 100]: [Training] **CE = 0.15920662 * 59999999**; totalSamplesSeen = 59999999; learningRatePerSample = 9.9999997e-05; epochTime=641.392s`
Final Results: Minibatch[1-3510]: CE = 0.32190538 * 3592929`
Finished Epoch[ 1 of 100]: [Validate] CE = 0.32190538 * 3592929`
```
