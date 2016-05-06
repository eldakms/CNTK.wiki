# 1. Introduction 

CNTK currently supports three parallel SGD algorithms: 

1.  [_ModelAveragingSGD_](#21-modelaveragingsgd) 
2.  [_DataParallelSGD_](#22-dataparallelsgd)
3.  [_BlockMomentumSGD_](#23-blockmomentumsgd)

##### Notes on SGD Algorithm implementations location and licensing.

As explained in the [corresponding Wiki section](./Enabling-1bit-SGD) the complete CNTK has two licenses, that applicable to different components of the kit:

* [CNTK License](https://github.com/Microsoft/CNTK/blob/master/LICENSE.md)
* [CNTK 1bit-SGD License](https://cntk1bitsgd.codeplex.com/license)

The second license is specific for the 1-bit Stochastic Gradient Descent (1bit-SGD) component and is more restrictive, than the main CNTK license.

*ModelAveragingSGD* implementation is stored with the main CNTK code and is licensed under the [main CNTK License](https://github.com/Microsoft/CNTK/blob/master/LICENSE.md).

*DataParallelSGD* may be used **with or without** 1bit-SGD. When *DataParallelSGD* is used **without** 1bit-SGD it is licensed under the [main CNTK License](https://github.com/Microsoft/CNTK/blob/master/LICENSE.md). When it is used **with** 1bit-SGD it is licensed under the [CNTK 1bit-SGD License](https://cntk1bitsgd.codeplex.com/license).

*BlockMomentumSGD* is **always** licensed under the [CNTK 1bit-SGD License](https://cntk1bitsgd.codeplex.com/license) irrespective of the usage scenario. Note, that to obtain the source code implementation for this algorithm, you need to follow the [instructions for enabling 1bit-SGD](./Enabling-1bit-SGD) even if you do not plan to use 1bit-SGD itself.


# 2. Configuration to Enable Parallel Training in CNTK

To enable parallel training in CNTK, it is first necessary to turn on the following switch in
either the configuration file or in the command line: 

```
parallelTrain=true
```

Secondly, the `SGD` block in the config file should contain a sub-block named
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
The name of the sub-block should equal to `parallelizationMethod`. (mandatory)
    


##  2.1 ModelAveragingSGD

*ModelAveragingSGD* is an implementation of the model averaging algorithm
detailed in [1,2] without the use of natural gradient. The idea here is to let
each worker processes a subset of data, but averaging the model parameters
from each worker after a specified period. 

To use ModelAveragingSGD, it is required to have a sub-block named
`ModelAveragingSGD` in the `SGD` block with the following options:

1.  `syncPeriod` specifies the number of samples that each worker need to
process before a model averaging is conducted. The default value is 40,000.

### 2.1.1 _Using ModelAveragingSGD_

Our experience on various speech tasks indicates that ModelAveragingSGD often
yields comparable word recognition accuracy as the standard SGD, and achieves
almost linear speed-up when the number of workers are less than or equal to 8. However, to
make *ModelAveragingSGD* effective and efficient, users need to tune some
hyper-parameters: 

-   `minibatchSize` or `nbruttsineachrecurrentiter`. Suppose n workers are
used in the ModelAveragingSGD, the current distributed reading implementation
will load 1/n mini-batch for each worker. Therefore, to make sure each worker
produces the same throughput as the standard SGD, it is necessary to enlarge
the mini-batch  size by n times. For models are trained using frame-mode
randomization, this can be achieved by enlarging
`minibatchSize` by n times; for models are trained using sequence-mode
randomization, such as RNNs, this can be done by increasing
`nbruttsineachrecurrentiter` by n times. 

- `learningRatesPerSample`. Our experience indicates that to get similar
convergence as the standard SGD, it is necessary to increase the
learningRatesPerSample by n times. An explanation can be found in [3].
Since the learning rate is increased, an extra care is needed to make sure the
training does not diverge. For example, use the `AutoAdjust` settings to
reload the previous best model if an increase in training criterion is
observed.

- **warm start**. It is found that ModelAveragingSGD usually converges better if
it is started from a seed model which is trained by the standard SGD
algorithm. On our speech recognition tasks, we found that starting from seed
models which were previously trained on 24 hours (8.6 million samples) to 120 hours (43.2
million samples) data using standard SGD, converged equally well. 


Following is an example of `ModelAveragingSGD` configuration section:
```
   learningRatesPerSample=0.002
   # increase the learning rate by 4 times for 4-GPU training. 
   # learningRatesPerSample=0.0005
   # 0.0005 is the optimal learning rate for single-GPU training.
   ParallelTrain=[
            parallelizationMethod=ModelAveragingSGD
            distributedMBReading=true
            syncPerfStats=20
            ModelAveragingSGD=[
               syncPeriod=40000
            ]
        ]
```





##  2.2 DataParallelSGD 
[coming soon ... ]


##  2.3 BlockMomentumSGD

*BlockMomentumSGD* is the implementation of the BMUF (blockwise model update
    and filtering), a.k.a., Block Momentum algorithm in [3]. 
The following figure summarizes the procedure in the block momentum algorithm. 

![bm](figures/bm.jpg)


To use BlockMomentumSGD, it is required to have a sub-block named
`BlockMomentumSGD` in the `SGD` block with the following options: 


1. `syncPeriod`. This is similar to the `syncPeriod` in `ModelAveragingSGD`,
    which specifies how frequent a model synchronization is performed. The
    default value for `BlockMomentumSGD` is 120,000.

2.  `resetSGDMomentum`. This means after every synchronization point, 
    the smoothed gradient used in local SGD will be set as 0. 
    The default value of this variable is true. 

3.  `useNesterovMomentum`. This means the Nestrov style block momentum is applied. 
See [3] for more details. The default value of this variable is true. 

The block momentum and block learning rate are usually automatically set
according to the number of workers used, i.e., 
    
            block_momentum = 1.0 - 1.0/num_of_workers ; 
            block_learning_rate = 1.0 ; 

Our experience indicates that these settings often yield similar 
convergence as the standard SGD algorithm up to 64 GPUs, which is the largest
experiment we performed. It is also possible to manually specify the these parameters
using the following options: 

-   `blockMomentumAsTimeConstant` specifies the time constant of the low-pass filter 
in block-level model update. It is calculated as: 
    
```
    blockMomentumAsTimeConstant = -syncPeriod / log(block_momentum)
    #or inversely 
    block_momentum= exp(-syncPeriod/blockMomentumAsTimeConstant)
```

-  `blockLearningRate` specifies the block learning rate. 


Following is an example of BlockMomentumSGD configuration section:

```
   learningRatesPerSample=0.0005
   # 0.0005 is the optimal learning rate for single-GPU training. 
   # Use it for BlockMomentumSGD as well 
    ParallelTrain=[
            parallelizationMethod=BlockMomentumSGD
            distributedMBReading=true
            syncPerfStats=5
            BlockMomentumSGD=[
                syncPeriod = 120000
                resetSGDMomentum = true
                useNesterovMomentum = true
            ]
        ]
```

### 2.3.1  _Using BlockMomentumSGD_ 

#### 1.  Re-tunning learning parameters 

- Similar to the ModelAveragingSGD, to achieve similar throughput per worker, it
is necessary to increase the number of samples in a minibatch proportional to the
number of workers. This can be achieved by adjusting `minibatchSize` or
`nbruttsineachrecurrentiter`, depending on whether frame-mode randomization is used. 

- Unlike ModelAveragingSGD, there is no need to adjust the learning rate.  

- Similar to ModelAveragingSGD, BlockMomentumSGD converges better if a warm
start is used.
    

#### 2.  ASR experiments

We used BlockMomentumSGD and the DataParallelSGD (1bit) algorithms to train
DNNs and LSTMs on a
2600 hours en-us speech recognition task, and compared word recognition
accuracies and the speed-up factors. The following tables and figures shows
the results (\*). 


![compare](figures/bmcompare.png)


(\*): Peak speed-up factor: for 1-bit, measured by the maximum speed-up factor (compared with SGD baseline) achieved in one minibatch; for BMUF, measured by the maximum speed-up achieved in one block; 
Average speed-up factor: the elapsed time in SGD baseline divided by the
observed elapsed time. These two metrics are introduced due to the latency in
I/O can greatly affect the average speed-up factor measurement, especially
when the synchronization is performed at the mini-batch level. At the same time the maximum speed-up
factor is relatively robust.



#### 3.  Caveat
-   It is recommended to set `resetSGDMomentum` to true; otherwise it often
leads to divergence of training criterion. Resetting SGD momentum to 0 after
every model synchronization essentially cuts off the contribution from the last mini-batches, therefore it
is recommended not to use a large SGD momentum. For example, when the
`syncPeriod` is 120,000, we observe a significant accuracy lost if the momentum
used for SGD is 0.99. Reducing the SGD momentum to 0.9, 0.5 or even 0.0 gives
similar accuracies as the one can achieved by the standard SGD algorithm. 

- BlockMomentumSGD delays the model updates which should occur in one block to
the following blocks. Therefore it is necessary to make sure that enough
number of model synchronizations are performed during the training stage. A
quick check is to use `blockMomentumAsTimeConstant`. It is recommended that
the number of unique training samples, N,  should satisfy the following
equation: 


    N >= blockMomentumAsTimeConstant * num_of_workers ~= syncPeriod * num_of_workers^2 


The approximation stems from the following facts: 1) blockMomentum is often set as
`(1-1/num_of_workers)` ; 2) `log(1-1/num_of_workers)~=-num_of_workers`.



# 3. Use Parallel Training in CNTK

The parallelization in CNTK is implemented based MPI. Given a configuration
which is edited to enable parallel training, the following command can be used
to start an MPI process using Microsoft HPC Pack 2012 for example. 

-   Parallel training on the same machine: 
    
    ```
    mpiexec -np %num_worker% %cntk% configFile=%config%
    ```

-   Parallel training across multiple computing nodes: 
    
    ```
    mpiexec --hosts %num_nodes% %name_of_node1% %num_workers_on_node1% ... %cntk% configuration=%config 
    ```
    You may need to start SMPD on all the computing nodes. More details can be
    found from
    [here](https://technet.microsoft.com/en-us/library/cc947675.aspx)




#  References 

1.  M. Zinkevich, M. Weimer, L. Li, and A. J. Smola, "*Parallelized
stochastic gradient descent,*" in Proceedings of Advances in NIPS, 2010, pp. 2595–2603.

2. D. Povey, X. Zhang, and S. Khudanpur, "*Parallel training
of dnns with natural gradient and parameter averaging*," in Proceedings of the
International Conference on Learning Representations, 2014. 

3. K. Chen and Q. Huo, "*Scalable training of deep learning
machines by incremental block training with intra-block
parallel optimization and blockwise model-update filtering,*"
in Proceedings of ICASSP, 2016.
