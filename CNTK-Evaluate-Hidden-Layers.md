# CNTK Evaluate Hidden Layers

This page describes how to obtain a trained model's hidden layer’s values during evaluation using the EvalDLL/EvalWrapper modules.
### Overview
A CNTK model is built on interconnected layers. Some of these layers can be evaluated using the EvalDLL because they are tagged as being 'output' layers. In order to expose other layers through the EvalDLL, these layers must be tagged as output layers by adding them to the OutputNodes property.

For example, the `01_OneHidden.cntk` configuration file refers to the `01_OneHidden.ndl` file for the network definition. In this network description file, we have two layers defined:

    h1 = DNNSigmoidLayer(featDim, hiddenDim, featScaled, 1)  
    ol = DNNLayer(hiddenDim, labelDim, h1, 1)  

But only one layer is marked as an output:

    OutputNodes = (ol)

Thus, the EvalDLL can only return values pertaining to the `ol` layer during evaluation.

As an option we could just add the `h1` layer as an output, and that layer would be available for reading during evaluation:

    OutputNodes=(h1:ol)

**However this implies the model would need to be (re)trained with this configuration.**

If the model has already been trained, and re-training is not an option, there is an alternate way to modify the trained model so that other layers can be exposed as output layers.

This alternate method to re-training, will modify an already trained model using a MEL (Model Edit Language) script and thus mark the layer(s) as output(s). The steps to enable a layer as an output layer on a trained model are the following:
* Add a new configuration file similar to the original file invoking an **edit** command involving a MEL script.
* Add the MEL script file for re-defining the outputNodes property to include the desired layer(s).
* Run CNTK with the new configuration and MEL files against the trained model, producing a new trained model with the desired output layers.

**These steps DO NOT RE-TRAIN the model, they simply expose the desired layer(s) as output layers.**

### The rest of this page will go through the previous steps using the 01_OneHidden model located in the <cntk>\Examples\Images\MNIST folder as an example.

First, we need a new configuration file for `01_OneHidden` based on the original one but adding a new edit command for modifying the trained network. Assume the new configuration file is named `01_OneHidden_h1.cntk`, and located in the Config folder. This file contains the following definition:

    # Parameters can be overwritten on the command line
    # for example: cntk configFile=myConfigFile RootDir=../.. 
    # For running from Visual Studio add
    # currentDirectory=$(SolutionDir)/<path to corresponding data folder> 
    RootDir = ".."
    
    ConfigDir = "$RootDir$/Config"
    DataDir = "$RootDir$/Data"
    OutputDir = "$RootDir$/Output"
    ModelDir = "$OutputDir$/Models"
    
    deviceId = -1 #"auto"
    
    command = edit
    
    precision = "float"
    modelPath = "$ModelDir$/01_OneHidden"
    ndlMacros = "$ConfigDir$/Macros.ndl"
    
    # comment the following line to write logs to the console 
    #stderr = "$OutputDir$/01_OneHidden_out"
    traceLevel=1
    numMBsToShowResult=500
    
    #networkDescription = "$ConfigDir$/01_OneHidden.ndl"
    edit=[    
        action=edit
        CurModel = "$ModelDir$/01_OneHidden"
        NewModel = "$ModelDir$/01_OneHiddenMod"
        editPath = "$ConfigDir$/editOutput.mel"
    ]

Notice the `edit` action which will take the originally trained model (`01_OneHidden`) and modify it into a new model (`01_OneHiddenMod`) using the `editOutput.mel` script.

Second, we add a MEL script file to mark the network’s h1 layer as output (assume this file name 01_OneHidden.mel):

    m1 = LoadModel($CurModel$, format=cntk)
    SetDefaultModel(m1)
    
    m1 = [
        featDim = 784
        labelDim = 10
        hiddenDim = 200

        features = Input(featDim)
        featScale = Const(0.00390625)
        featScaled = Scale(featScale, features)
        labels = Input(labelDim)
    
        # DNNSigmoidLayer and DNNLayer are defined in Macros.ndl
        h1 = DNNSigmoidLayer(featDim, hiddenDim, featScaled, 1)
        ol = DNNLayer(hiddenDim, labelDim, h1, 1)
    
        ce = CrossEntropyWithSoftmax(labels, ol)
        err = ErrorPrediction(labels, ol)
    
        # Special Nodes
        FeatureNodes = (features)
        LabelNodes = (labels)
        CriterionNodes = (ce)
        EvalNodes = (err)
        OutputNodes = (h1:ol)
    ]

    SaveModel(m1, $NewModel$, format=cntk)


This file contains the network definition found in `01_OneHidden.cntk`, as well as a modified `OutputNodes` property:

`OutputNodes = (h1:ol)`

In this case we prepended the `h1` layer to the list of output layers. We use the colon character (‘:’) to delimit layers.

Finally, with these two files in the Config directory, we can now run CNTK to edit the network (we run from the Data directory):

`cntk configFile=”../Config/01_OneConfig_h1.cntk”`

After running (successfully) we have the `01_OneHiddenMod` model in the Output/Models directory.
Running the C# Example (CSEvalClient), its output shows in the `EvaluateModelMultipleLayers` method the output of both the `h1` and `ol` layers.
