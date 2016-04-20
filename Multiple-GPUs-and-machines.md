# Introduction 

CNTK currently supports three parallel SGD algorithms: 

1.  [_ModelAveragingSGD_](###ModelAveragingSGD) 
2.  [_DataParallelSGD_](###DataParallelSGD)
3.  [_BlockMomentumSGD_](###BlockMomentumSGD)

Please note that _DataParallelSGD_ and _BlockMomentumSGD_ are optional
components under a different license than the rest of CNTK. You may 
find 1bit-SGD license more restrictive than CNTK license:

* [CNTK License](https://github.com/Microsoft/CNTK/blob/master/LICENSE.md)
* [CNTK 1bit-SGD License](https://cntk1bitsgd.codeplex.com/license)

It also requires some additional setup steps to enable either
_DataParallelSGD_ or _BlockMomentumSGD_. For details, see the
[instruction](Enabling-1bit-SGD.md).  


## Configuration to Enable Parallel Training in CNTK

To enable parallel training in CNTK, it is first necessary to turn on the following switch in
either the configuration file or in the command line: 

```
parallelTrain=true
```

Secondly, the SGD block in the config file should contain a sub-block named
`ParallelTrain` with the following arguments: 

1. `parallelizationMethod`: (mandatory) legitimate values are `ModelAveragingSGD`,  `DataParallelSGD`  and `BlockMomentumSGD`

    This specifies which parallel algorithm to be used. 

2. `distributedMBReading` : (optional) accepts boolean value: `true` or `false`; default is `false`

    It is recommended to turn distributed minibatch reading on to minimize the
    I/O cost in each worker. 

3.  `parallelizationStartEpoch`: (optional) accepts integer value; default is 1.

    This specifies starting from which epoch,  parallel training
    algorithms are used; before that all the workers doing the same training,
    but only one worker is allowed to save the model. This option can be
    useful if parallel training requires some "warm-start" stage. 

4.  `syncPerfStats`: (optional) accepts integer value; default is 0. 

    This specifies how frequently the performance statistics will be printed
    out. Those statistics includes the time spent on communication and/or
    computation in a synchronization period, which can be useful to understand
    the bottleneck of parallel training algorithms. 

    0 means no statistics will be printed out. Other values specifies how
    often the statistics will be printed out. For example, `syncPerfStats=5`
    means statistics will be printed out after every 5 synchronizations. 

5. A sub-block which specifies details of each parallel training algorithm.
The name of the sub-block should equal to `parallelizationMethod`. 
    


###  ModelAveragingSGD

###  DataParallelSGD 

###  BlockMomentumSGD
