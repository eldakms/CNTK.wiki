To build more complicated networks, you need to use the NDL network builder which has the parameters listed below. Detailed description on NDL can be found on the [[NDL Basic Concepts]] page and the corresponding subpages. To use the NDL network builder specify a block similar to this:

    NDLNetworkBuilder = [
        networkDescription = "$ConfigDir$/yourNetwork.ndl"
    ]

where `yourNetwork.ndl` contains the network described using NDL. The `NDLNetworkBuilder` block has the following parameters:

* `networkDescription`: the file path of the NDL script to execute. If there is no `networkDescription` file specified then the NDL is assumed to be in the same configuration file as the `NDLNetworkBuilder` subblock, specified with the run parameter. Note that only one file path may be specified via the `networkDescription` parameter. To load multiple files of macros, use the `ndlMacros` parameter.

* `run`: the block of the NDL that will be executed. If an external NDL file is specified via the `networkDescription` parameter, the `run` parameter identifies a block in that file. This parameter overrides any `run` parameters that may
already exist in the file. If no `networkDescription` file is specified, the `run` parameter identifies a block in the current configuration file.

* `load`: the blocks of NDL scripts to load. Multiple blocks can be specified via a ":" separated list. The blocks specified by the `load` parameter typically contain macros (see [[NDL Macros]]) for use by the `run` block. Similar to the `run` parameter, the `load` parameter identifies blocks in an external NDL file and overrides any `load` parameters that may already exist in the file, if a file is specified by the `networkDescription` parameter. If no `networkDescription` file is specified, `load` identifies a block in the current configuration file.

* `ndlMacros`: the file path where NDL macros may be loaded. This parameter is usually used to load a default set of NDL macros that can be used by all NDL scripts. Multiple NDL files, each specifying different sets of macros, can be loaded by specifying a "+" separated list of file paths for this `ndlMacros` parameter. In order to share macros with other command blocks such as model editing language (MEL) blocks (see [[Model Editing Language (MEL)]]), you should define it at the root level of the configuration file.

* `randomSeedOffset`: a non-negative random seed offset value in initializing the learnable parameters. The default value is `0`. This allows users to run experiments with different random initialization.