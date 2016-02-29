Besides commands, there are several top-level configurations that you can set. The following is the taken form the Simple2d [example](Examples):

    RootDir = ".."
    
    ConfigDir = "$RootDir$/Config"
    DataDir = "$RootDir$/Data"
    OutputDir = "$RootDir$/Output"
    ModelDir = "$OutputDir$/Models"
    
    # deviceId=-1 for CPU, >=0 for GPU devices, "auto" chooses the best available device
    deviceId = -1
    
    command = Simple_Demo_Train:Simple_Demo_Test
    
    precision = "float"
    traceLevel = 1
    modelPath = "$ModelDir$/simple.dnn"

You can add comments or comment out lines using `#`. You can define variables like `RootDir` above and use them later using `$RootDir$`. Variables can be overwritten on the command line by simply specifying them as additional arguments. The following top level configurations are available:

## Stderr
All logging information in CNTK is sent to standard error, and will appear on the console screen. You can redirect the logging information to a file with the `stderr` parameter. The value of the `stderr` parameter defines the folder and the prefix of the log file. The suffix is determined by the command block executed. For example, if you set `stderr="c:\cntk\log\cntk` and the command block `mnistTrain` is to be executed then the full log file name will be `c:\cntk\log\cntk_mnistTrain.log`. It is important to note that this file is overwritten on subsequent executions if the `stderr` parameter and the command being run are identical.

## DeviceId
CNTK supports CPU and GPU computation. Users can determine what device to use by setting the `deviceId` parameter. The possible values are
* `auto`: choose the best device available. If multiple GPUs are available, it will choose the fastest, least busy GPU. If no usable GPUs can be found CPU will be used.

* `cpu` or `-1`: use the CPU for all computation.

* a non-negative integer: use the GPU identified by this number to carry out all computation.

## ExcludedDevices
This option is meant to be used in conjunction with the 'DeviceId = auto' automatic device selection setting. An explicit list of device ids (separated by ':') can be specified here to exclude from the device selection process. For example, to avoid using the CPU, set 'ExcludedDevices =-1'.

## Precision
The precision of the floating point values determines the tradeoff between the numerical accuracy and the training and testing speed. In CNTK the precision is specified at the top-level as `precision = "float"` The valid values are `float` (default) and `double`. For most experiments you should use float since it’s significantly faster, especially when running under GPUs. To run gradient check you should set precision to double.

## NumCPUThreads
The NumCPUThreads parameter determines the maximum CPU threads used for CPU math operations. In CNTK it is specified at the top-level as `NumCPUThreads = 4`. By default the value is `0`, which means using what ever number of threads determined by MKL, ACML, or OpenMP. If a positive number is specified, the number of threads will not be larger than the value specified and the number of hardware concurrency. If a negative number is specified, the actual number of thread will be the sum of the number of hardware concurrency and this value floored at 1. 

## TraceLevel
The `traceLevel` parameter is uniformly used by the code in CNTK to specify how much extra output (verbosity) is desired as in 

`traceLevel = 0 # larger values mean more output`

The default value is `0` and specifies minimal output. The higher the number the more output can be expected. Currently `0` (limited output), `1` (medium output) and `2` (verbose output) are the only values supported.

