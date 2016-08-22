The HTKMLFReader can be configured to read multiple label streams. The example below is taken from 
[[TrainMultiTask.cntk]](../Examples/Speech/Miscellaneous/TIMIT/config/TIMIT_TrainMultiTask.cntk)
```
    reader=[
        readerType=HTKMLFReader
        ...
        labels=[
            mlfFile=$MlfDir$/TIMIT.train.align_cistate.mlf.cntk
            labelMappingFile=$MlfDir$/TIMIT.statelist
            labelDim=183
            labelType=Category
        ]
        regions=[
            mlfFile=$MlfDir$/TIMIT.train.align_dr.mlf.cntk
            labelDim=8
            labelType=Category
        ]
]

```