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
hammingLoss(y,p) = SumElements(If(Greater(y.*Constant(2) - Constant(1)).*(p-Constant(0.5)), Constant(0)), Constant(0), Constant(1)))
hl = hammingLoss(multiLabels,probabilities)
evaluationNodes = (hl)
...
```
where p is the output of your last layer before you pass it through a sigmoid. This just checks whether p[i] has the same sign as 2*y[i]-1 (i.e. -1 or 1). If so, it evaluates to 0, otherwise to 1. Then it sums up all the outputs. 