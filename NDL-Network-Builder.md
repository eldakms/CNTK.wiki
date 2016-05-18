Custom networks are described in CNTK's custom network description language "BrainScript." You need to use the BrainScript network builder which has the parameters listed below. Detailed description on the network description language can be found on the [[Basic Concepts]] page and the corresponding subpages. There are two forms of using the BrainScript network builder. To describe your network in an external file, specify a block similar to this:

    BrainScriptNetworkBuilder = (new ComputationNetwork
        include "yourNetwork.bs"
    )

where `yourNetwork.bs` contains the network described using NDL. In the above form, `yourNetwork.bs` is searched for first in the same directory as the config file, and if not found, in the directory of the CNTK executable. Both absolute and relative pathnames are accepted here. E.g., `bs/yourNetwork.bs` means a file located in a directory `bs` next to your config file (or alternatively in the CNTK executable directory). A special directory name `...` (as in `.../yourNetwork.bs`) always refers to the directory of the config file.

Alternatively, you can define your network inline, inside the config file. This can simplify configuration if you don't plan to share the same brain script across multiple configurations. Use this form:

    BrainScriptNetworkBuilder = [
        # insert network description here
    ]

#### Legacy NDLNetworkBuilder

In older versions of CNTK, the network builder was called `NDLNetworkBuilder`. `NDLNetworkBuilder` is now deprecated. Its syntax is:

    NDLNetworkBuilder = [
        networkDescription = "yourNetwork.ndl"
    ]

The `NDLNetworkBuilder` block has the following parameters:

* `networkDescription`: the file path of the network description file. With the deprecated `NDLNetworkBuilder`, it was customary to use the file extension `.ndl`. If there is no `networkDescription` parameter specified then the network description is assumed to be inlined in the same `NDLNetworkBuilder` subblock, specified with the `run` parameter below. Note that only one file path may be specified via the `networkDescription` parameter. To load multiple files of macros, use the `ndlMacros` parameter.

* `run`: the block of the NDL that will be executed. If an external NDL file is specified via the `networkDescription` parameter, the `run` parameter identifies a block in that file. This parameter overrides any `run` parameters that may
already exist in the file. If no `networkDescription` file is specified, the `run` parameter identifies a block in the current configuration file.

* `load`: the blocks of NDL scripts to load. Multiple blocks can be specified via a ":" separated list. The blocks specified by the `load` parameter typically contain macros (see [[Macros]]) for use by the `run` block. Similar to the `run` parameter, the `load` parameter identifies blocks in an external NDL file and overrides any `load` parameters that may already exist in the file, if a file is specified by the `networkDescription` parameter. If no `networkDescription` file is specified, `load` identifies a block in the current configuration file.

* `ndlMacros`: the file path where NDL macros may be loaded. This parameter is usually used to load a default set of NDL macros that can be used by all NDL scripts. Multiple NDL files, each specifying different sets of macros, can be loaded by specifying a "+" separated list of file paths for this `ndlMacros` parameter. In order to share macros with other command blocks such as model editing language (MEL) blocks (see [[Model Editing Language (MEL)]]), you should define it at the root level of the configuration file.

* `randomSeedOffset`: a non-negative random seed offset value in initializing the learnable parameters. The default value is `0`. This allows users to run experiments with different random initialization.