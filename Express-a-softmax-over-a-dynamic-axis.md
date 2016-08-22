A softmax over a dynamic axis can be done via a recurrence
```
    SoftMaxOverSequence (z) = [
        runningLogSumExp = LogPlus (z, PastValue (0, runningLogSumExp, defaultHiddenActivation=-1e30)) #define a recursion
        logSumExp = Boolean.If (BS.Loop.IsLast (runningLogSumExp), # if last entry
                 /*then*/ runningLogSumExp,                        # then copy that
                 /*else*/ FutureValue (0, logSumExp))              # else just propagate to the front
        result = Exp (z - logSumExp)
    ].result
```