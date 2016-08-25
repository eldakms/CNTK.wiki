For multilabel classification you should avoid using CrossEntropy as it can only handle input vectors that sum to 1. A sensible alternative is to use a sum of logistic loss functions, one for each output
```
...
probabilities = DenseLayer {outputSize, activation=Sigmoid} (hidden)
logisticLoss = Logistic (multiLabels, probabilities)
trainingCriterion = (logisticLoss)
...
```
Apart from the loss itself you might want to monitor other metrics such as the number of incorrect predictions. There is no builtin expression for this but it can be expressed as
```
...
hammingLoss (y, p) = ReduceSum (LessEqual ((y .* Constant(2) - Constant(1)) .* (p-Constant(0.5)), Constant(0)))
hl = hammingLoss(multiLabels,probabilities)
evaluationNodes = (hl)
...
```
This just produce a 1 if  p[i]-0.5 has different sign from 2*y[i]-1 (i.e. -1 or 1) and 0 otherwise. Then it sums up all the outputs. 