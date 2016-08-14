(This tutorial is under construction)

# Hands-On Lab: Text Understanding with Recurrent Networks

This hands-on lab shows how to implement a recurrent network to process text,
for the ATIS tasks of slot tagging and intent classification.
We will start with a straight-forward embedding followed by a recurrent LSTM.
We will then extend it to include neighbor words and run bidirectionally.
Lastly, we will turn this system into an intent classifier.  

The techniques you will practice include:

* model description by composing layer blocks instead of writing formulas
* creating your own layer block
* parallel training

We assume that you are familiar with basics of deep learning, and these specific concepts:

* recurrent networks
* text embedding

### Prerequisites

We assume that you have already installed CNTK and can run the CNTK command.
This tutorial will be given at KDD 2016 and requires a recent build,
please [see here](./CNTK-Binary-Download-and-Configuration) for setup instructions.
After end of August 2016, you can just download the standard CNTK binary,  [see here](./CNTK-Binary-Download-and-Configuration) for setup instructions.

Next, please download this small ZIP archive with the files for this tutorial, expand them,
and set your working directory to the root (Tutorials/SLUHandsOn).
The files you will be working with are:

* [`SLUHandsOn.cntk`](https://github.com/Microsoft/CNTK/blob/master/Tutorials/SLUHandsOn/SLUHandsOn.cntk): The CNTK configuration file we will introduce below and work with.
* [`slu.forward.nobn.cmf`](https://github.com/Microsoft/CNTK/blob/master/Tutorials/SLUHandsOn/slu.forward.nobn.cmf), [`slu.forward.cmf`](https://github.com/Microsoft/CNTK/blob/master/Tutorials/SLUHandsOn/slu.forward.cmf), [`slu.forward.lookahead.cmf`](https://github.com/Microsoft/CNTK/blob/master/Tutorials/SLUHandsOn/slu.forward.lookahead.cmf), and [`slu.forward.backward.cmf`](https://github.com/Microsoft/CNTK/blob/master/Tutorials/SLUHandsOn/slu.forward.backward.cmf): Pre-trained models that are the result of the respective
configurations we are developing throughout this tutorial.
* [`atis.train.ctf`] and [`atis.test.ctf`]: The training and test corpus,
already converted to CNTK Text Format (CTF).


## Task and Model Structure

The task we want to approach in this tutorial is slot tagging.
We use the [ATIS corpus](https://catalog.ldc.upenn.edu/LDC95S26).
ATIS contains human-computer queries from the domain of Air Travel Information Services,
and our task will be to annotate (tag) each word of a query whether it belongs to a
specific item of information (slot), and which one.

The data in your working folder has already been converted into the "CNTK Text Format."
Let's look at an example from the test-set file `atis.test.ctf`:

    19  |S0 178:1 |# BOS      |S1 14:1 |# flight  |S2 128:1 |# O
    19  |S0 770:1 |# show                         |S2 128:1 |# O
    19  |S0 429:1 |# flights                      |S2 128:1 |# O
    19  |S0 444:1 |# from                         |S2 128:1 |# O
    19  |S0 272:1 |# burbank                      |S2 48:1  |# B-fromloc.city_name
    19  |S0 851:1 |# to                           |S2 128:1 |# O
    19  |S0 789:1 |# st.                          |S2 78:1  |# B-toloc.city_name
    19  |S0 564:1 |# louis                        |S2 125:1 |# I-toloc.city_name
    19  |S0 654:1 |# on                           |S2 128:1 |# O
    19  |S0 601:1 |# monday                       |S2 26:1  |# B-depart_date.day_name
    19  |S0 179:1 |# EOS                          |S2 128:1 |# O

This file has 6 columns:

* a sequence id (19). There are 11 entries with this sequence id. This means that sequence 19 consists
of 11 tokens;
* column `S0`, which contains numeric word indices;
* a comment column denoted by `#`, to allow a human reader to know what the numeric word index stands for;
Comment columns are ignored by the system. `BOS` and `EOS` are special words
to denote beginning and end of sentence, respectively;
* column `S1` is an intent label, which we will only use in the last part of the tutorial;
* column `S2` is the slot label, represented as a numeric index; and
* another comment column that shows the human-readable label of the numeric label index.

The task of the neural network is to look at the query (column `S0`) and predict the
slot label (column `S2`).
As you can see, each word in the input gets assigned either an empty label `O`
or a slot label that begins with `B-` for the first word, and with `I-` for any
additional consecutive word that belongs to the same slot. ix 

The model we will use is a recurrent model consisting of an embedding layer,
a recurrent LSTM cell, and a dense layer to compute the posterior probabilities:


    slot label   "O"        "O"        "O"        "O"  "B-fromloc.city_name"
                  ^          ^          ^          ^          ^
                  |          |          |          |          |
              +-------+  +-------+  +-------+  +-------+  +-------+
              | Dense |  | Dense |  | Dense |  | Dense |  | Dense |
              +-------+  +-------+  +-------+  +-------+  +-------+
                  ^          ^          ^          ^          ^
                  |          |          |          |          |
              +------+   +------+   +------+   +------+   +------+   
         0 -->| LSTM |-->| LSTM |-->| LSTM |-->| LSTM |-->| LSTM |-->...
              +------+   +------+   +------+   +------+   +------+   
                  ^          ^          ^          ^          ^
                  |          |          |          |          |
              +-------+  +-------+  +-------+  +-------+  +-------+
              | Embed |  | Embed |  | Embed |  | Embed |  | Embed |
              +-------+  +-------+  +-------+  +-------+  +-------+
                  ^          ^          ^          ^          ^
                  |          |          |          |          |
    w      ------>+--------->+--------->+--------->+--------->+----... 
                 BOS      "show"    "flights"    "from"   "burbank"

Or, as a CNTK network description. Please have a quick look and match it with the description above:

        model = Sequential (
            EmbeddingLayer {150} :
            RecurrentLSTMLayer {} :
            DenseLayer {labelDim}
        )

## CNTK Configuration

### Config File

To train and test a model in CNTK, we need to provide a configuration file that tells CNTK what operations you want to run (`command` variable), and a parameter section for every command.

For the training command, CNTK needs to be told:

* how to read the data (`reader` section) 
* the model function and its inputs and outputs in the computation graph (`BrainScriptNetworkBuilder` section)
* hyper-parameters for the learner (`SGD` section)

For the evaluation command, CNTK needs to know how to read the test data (`reader` section).

The following is the configuration file we will start with. As you see, a CNTK configuration file is a text file consisting of definitions of parameters, which are organized in a hierarchy of records. You can also see how CNTK supports basic parameter replacement using the `$parameterName$` syntax. The actual file contains just a few more parameters than mentioned above, but please scan it and locate the configuration items just mentioned:

```
# CNTK Configuration File for creating a slot tagger and an intent tagger.

command = TrainTagger:TestTagger

makeMode = false ; traceLevel = 0 ; deviceId = "auto"

rootDir = "." ; dataDir  = "$rootDir$" ; modelDir = "$rootDir$/Models"

modelPath = "$modelDir$/slu.cmf"

vocabSize = 943 ; numLabels = 129 ; numIntents = 26    # number of words in vocab, slot labels, and intent labels

# The command to train the LSTM model
TrainTagger = {
    action = "train"
    BrainScriptNetworkBuilder = {
        inputDim = $vocabSize$
        labelDim = $numLabels$
        embDim = 150
        hiddenDim = 300

        model = Sequential (
            EmbeddingLayer {embDim} :                            # embedding
            RecurrentLSTMLayer {hiddenDim, goBackwards=false} :  # LSTM
            DenseLayer {labelDim, initValueScale=7}              # output layer
        )

        # features
        query      = Input {inputDim}
        slotLabels = Input {labelDim}

        # model application
        z = model (query)

        # loss and metric
        ce   = CrossEntropyWithSoftmax (slotLabels, z)
        errs = ErrorPrediction         (slotLabels, z)

        featureNodes    = (query)
        labelNodes      = (slotLabels)
        criterionNodes  = (ce)
        evaluationNodes = (errs)
        outputNodes     = (z)
    }

    SGD = {
        maxEpochs = 8 ; epochSize = 36000

        minibatchSize = 70

        learningRatesPerSample = 0.01*2:0.005*12:0.001
        gradUpdateType = "FSAdaGrad"
        gradientClippingWithTruncation = true ; clippingThresholdPerSample = 15.0

        firstMBsToShowResult = 10 ; numMBsToShowResult = 100
    }

    reader = {
        readerType = "CNTKTextFormatReader"
        file = "$DataDir$/atis.train.ctf"
        randomize = true
        input = {
            query        = { alias = "S0" ; dim = $vocabSize$ ;  format = "sparse" }
            intentLabels = { alias = "S1" ; dim = $numIntents$ ; format = "sparse" }
            slotLabels   = { alias = "S2" ; dim = $numLabels$ ;  format = "sparse" }
        }
    }
}

# Test the model's accuracy (as an error count)
TestTagger = {
    action = "eval"
    modelPath = $modelPath$
    reader = {
        readerType = "CNTKTextFormatReader"
        file = "$DataDir$/atis.test.ctf"
        randomize = false
        input = {
            query        = { alias = "S0" ; dim = $vocabSize$ ;  format = "sparse" }
            intentLabels = { alias = "S1" ; dim = $numIntents$ ; format = "sparse" }
            slotLabels   = { alias = "S2" ; dim = $numLabels$ ;  format = "sparse" }
        }
    }
}
```

### Running it

You can find the above configuration file under the name `SLUHandsOn.cntk` in the working folder.
To run it,
please execute the above configuration by this command:

    cntk  configFile=SLUHandsOn.cntk

This will execute our configuration, beginning with model training
as defined in the section we named `TrainTagger`.
After a somewhat chatty initial log output, you will soon see this:

    Training 722379 parameters in 18 out of 18 parameter tensors and 55 nodes with gradient

followed by output like this:

    Finished Epoch[ 1 of 8]: [Training] ce = 0.59620101 * 36004; errs = 8.391% * 36004
    Finished Epoch[ 2 of 8]: [Training] ce = 0.10831182 * 36016; errs = 2.121% * 36016
    Finished Epoch[ 3 of 8]: [Training] ce = 0.03597493 * 35987; errs = 0.864% * 35987
    Finished Epoch[ 4 of 8]: [Training] ce = 0.02824906 * 36001; errs = 0.731% * 36001
    Finished Epoch[ 5 of 8]: [Training] ce = 0.01450601 * 36003; errs = 0.375% * 36003
    Finished Epoch[ 6 of 8]: [Training] ce = 0.01570973 * 35993; errs = 0.433% * 35993
    Finished Epoch[ 7 of 8]: [Training] ce = 0.00944098 * 36003; errs = 0.269% * 36003
    Finished Epoch[ 8 of 8]: [Training] ce = 0.00936503 * 36000; errs = 0.269% * 36000

This shows how learning proceeds over epochs (passes through the data).
For example, after two epochs, the cross-entropy criterion, which we had named `ce` in
the configuration file, has reached 0.108 as measured on the 36016 samples of this epoch,
and that the error rate is 2.121% on those same 36016 training samples.

The 36016 comes from the fact that our configuration defined the epoch size as 36000.
The epoch size is the number of samples--counted as *word tokens*, not sentences--to
process between model checkpoints.
Since the sentences have varying length and do not necessarily sum up to
multiples of precisely 36000 words, you will see some small variation.

Once the training has completed (after about 2 minutes on a Titan-X),
CNTK will proceed with the `EvalTagger` action

    Final Results: Minibatch[1-1]: errs = 2.112% * 10984; ce = 0.13860562 * 10984; perplexity = 1.14867099

I.e., on our testing set, slot labels have been predicted with an error rate of 2.112%.
As a service, the error metric will also be expressed as a perplexity value. 

On a CPU-only machine, it can be 4 times slower.
To make sure early that the system is progressing,
you can enable tracing to see partial results, which should appear reasonably quickly:

    cntk  configFile=SLUHandsOn.cntk  traceLevel=1

    Epoch[ 1 of 8]-Minibatch[ -98-   1, 0.19%]: ce = 4.88844825 * 58; errs = 100.000% * 58
    Epoch[ 1 of 8]-Minibatch[ -97-   2, 0.39%]: ce = 4.88994150 * 68; errs = 100.000% * 68
    Epoch[ 1 of 8]-Minibatch[ -96-   3, 0.58%]: ce = 4.86496958 * 65; errs = 100.000% * 65
    ...

If you do not want to wait until this finishes, you can run an intermediate model, e.g.

    cntk  configFile=SLUHandsOn.cntk  command=TestTagger  modelPath=Model/slu.4
    Final Results: Minibatch[1-1]: errs = 2.922% * 10984; ce = 0.15126143 * 10984; perplexity = 1.16330074

or test our pre-trained model as well, which you can find in the working folder:

    cntk  configFile=SLUHandsOn.cntk  command=TestTagger  modelPath=slu.forward.nobn.cmf
    Final Results: Minibatch[1-1]: errs = 2.449% * 10984; ce = 0.13176048 * 10984; perplexity = 1.14083503

## Modifying the Model

In the following, you will be given tasks to practice modifying CNTK configurations.
The solutions are given at the end of this document... but please try without!

### About word on `Sequential()`

Before jumping to the tasks, let's have a look again at the model we just ran.
The model is described in what we call *function-composition style*.

        model = Sequential (
            EmbeddingLayer {embDim} :                            # embedding
            RecurrentLSTMLayer {hiddenDim, goBackwards=false} :  # LSTM
            DenseLayer {labelDim, initValueScale=7}              # output layer
        )

We need to explain two things: the meaning of the colon (`:`) and `Sequential()`.
The colon is BrainScript's syntax of expressing arrays. For example,
`(F:G:H)` is an array with three elements, `F`, `G`, and `H`.

`Sequential()` is a powerful BrainScript operation that,
in a nutshell, allows to express a very common situation in neural networks
where an input is processed by a progression of layers.
`Sequential()` takes an array of functions as its argument,
and returns a *new* function that invokes these function in order,
each time passing the output of one to the next.
For example,

	FGH = Sequential (F:G:H)
    y = FGH (x)

means the same as

    y = H(G(F(x))) 

This is known as ["function composition"](https://en.wikipedia.org/wiki/Function_composition),
and is especially convenient for expressing neural networks, which often have this form:

         +-------+   +-------+   +-------+
    x -->|   F   |-->|   G   |-->|   H   |--> y
         +-------+   +-------+   +-------+

Coming back to our model at hand, the Sequential expression simply
says that our model has this form:

         +-----------+   +----------------+   +------------+
    x -->| Embedding |-->| Recurrent LSTM |-->| DenseLayer |--> y
         +-----------+   +----------------+   +------------+
 
### Task 1: Add Batch Normalization

We now want to add new layers to the model, specifically batch normalization.

Batch normalization is a popular technique for speeding up convergence.
It is often used for image-processing setups, for example our other [hands-on lab on image
recognition](./Hands-On-Labs-Image-Recognition).
But turns out, it works well for recurrent models, too!
  
So your task will be to insert batch-normalization layers before and after the recurrent LSTM layer.
If you have completed the [hands-on labs on image processing](./Hands-On-Labs-Image-Recognition),
you may remember that the batch-normalization layer has this form:

    BatchNormalizationLayer {normalizationTimeConstant=2048}

(the time-constant parameter is important).
So please go ahead and modify the configuration and see what happens.

If everything went right, you will notice not only improved convergence speed (`ce` and `errs`)
compared to the previous configuration,
but also a better error rate of 2.3% (compared to 2.45%):

    Training 723279 parameters in 22 out of 22 parameter tensors and 61 nodes with gradient:

    Finished Epoch[ 1 of 8]: [Training] ce = 0.56417098 * 36004; errs = 8.127% * 36004
    Finished Epoch[ 2 of 8]: [Training] ce = 0.11645778 * 36016; errs = 2.355% * 36016
    Finished Epoch[ 3 of 8]: [Training] ce = 0.04839678 * 35987; errs = 1.253% * 35987
    Finished Epoch[ 4 of 8]: [Training] ce = 0.04240346 * 36001; errs = 1.136% * 36001
    Finished Epoch[ 5 of 8]: [Training] ce = 0.02809479 * 36003; errs = 0.789% * 36003
    Finished Epoch[ 6 of 8]: [Training] ce = 0.02552651 * 35993; errs = 0.731% * 35993
    Finished Epoch[ 7 of 8]: [Training] ce = 0.02146831 * 36003; errs = 0.644% * 36003
    Finished Epoch[ 8 of 8]: [Training] ce = 0.01916251 * 36000; errs = 0.603% * 36000

    Final Results: Minibatch[1-1]: errs = 2.312% * 10984; ce = 0.14661228 * 10984; perplexity = 1.15790493

(If you don't want to wait for the training to complete, you can find
the resulting model under the name `slu.forward.cmf`.)

Please see the solution [here](#solution-1-add-batch-normalization).

### Task 2: Add a Lookahead 

Our recurrent model suffers from a structural deficit:
Since the recurrence runs from left to right, the decision for a slot label
has no information about upcoming words.
Your task will be to modify the model such that
the input to the recurrence consists not only of the current word, but also of the next one
(lookahead).
The model should be modified in function-composition style.
Hence, you will need to write a BrainScript function that does the following:

* take one input;
* compute the immediate "future value" of this input using the `FutureValue()` function (use this specific form: `FutureValue (0, input, defaultHiddenActivation=0)`); and
* concatenate the two into a vector of twice the embedding dimension using `Splice()` (use this form: Splice `(x:y)`)

and then insert this function into the `Sequence()`.

If all goes well, you will see the following output:

    Training 903579 parameters in 22 out of 22 parameter tensors and 63 nodes with gradient:

    Finished Epoch[ 1 of 8]: [Training] ce = 0.58844200 * 36004; errs = 8.257% * 36004
    Finished Epoch[ 2 of 8]: [Training] ce = 0.11094701 * 36016; errs = 2.163% * 36016
    Finished Epoch[ 3 of 8]: [Training] ce = 0.03526089 * 35987; errs = 0.850% * 35987
    Finished Epoch[ 4 of 8]: [Training] ce = 0.02810524 * 36001; errs = 0.719% * 36001
    Finished Epoch[ 5 of 8]: [Training] ce = 0.01161039 * 36003; errs = 0.308% * 36003
    Finished Epoch[ 6 of 8]: [Training] ce = 0.01463249 * 35993; errs = 0.378% * 35993
    Finished Epoch[ 7 of 8]: [Training] ce = 0.00775201 * 36003; errs = 0.206% * 36003
    Finished Epoch[ 8 of 8]: [Training] ce = 0.00718865 * 36000; errs = 0.200% * 36000

    Final Results: Minibatch[1-1]: errs = 2.012% * 10984; ce = 0.14207576 * 10984; perplexity = 1.15266397

This worked! Knowing what the next word is allows the slot tagger to reduce its
error rate from 2.3% to 2%.

(If you don't want to wait for the training to complete, you can find
the resulting model under the name `slu.forward.lookahead.cmf`.)

Please see the solution [here](#solution-2-add-a-lookahead).

### Task 3: Bidirectional Recurrent Model

So, knowledge of future words help. So instead of a one-word lookahead,
why not look ahead until the end of the sentence, through a backward recurrence?
Let us create a bidirectional model.

Your task is to implement a new layer that realizes
performs both a forward and a backward recursion over the data, and
concatenates the output vectors.

Note, however, that this differs from the previous task in that
the bidirectional layer contains learnable model parameters.
The pattern to implement a layer with model parameters is to write a *factory function*
that creates a *function object*.
A function object, also known as *functor*, is an object that is both a function and an object.
Which means nothing else that it contains data yet still can be invoked as if it was a function.

For example, `LinearLayer{outDim}` is a factory function that returns a function object that contains
a weight matrix `W`, a bias `b`, and a function to compute `W * input + b`.
Invoking `LinearLayer{1024}` creates this function object, which can then be used
like any other function, for example immediately: `LinearLayer{1024}(x)`. 

Confused? Let's take an example: Let us implement a new layer xxx
a linear layer that is followed by batch normalization could be written as follows:

    LinearLayerWithBN {outDim} = {
        F = LinearLayer {outDim}
        G = BatchNormalization {normalizationTimeConstant=2048}
        apply (x) = G(F(x))
    }.apply

Invoking this function will first create a record (indicated by `{...}`) with three members: `F`, `G`,
and `apply`. In this example, all three members are functions themselves.
Appending `.apply` to this expression means what `.x` always means, to
access a record member. Thus, e.g. calling `LinearLayerWithBN{1024}` will first
create an object containing a linear-layer function called `F`, a batch-normalization function `G`,
and `apply` which is the function that implements the actual operation of this layer
using `F` and `G`.

Now back to our task at hand. You will now need to create a factory function
that creates two recurrence layers, and then an `apply (x)` function to
apply both to the `x` and concatenate the two results.

Please give it a try. To know how to realize a backward recursion in CNTK,
please take a hint from how the forward recursion is done.
Please also do the following:
* remove the one-word lookahead you added in the previous
task, which we aim to replace; and
* change the `hiddenDim` parameter from 300 to 150, to keep the total number of model parameters
limited.

Running this model with produce the following output:

    raining 543279 parameters in 37 out of 37 parameter tensors and 110 nodes with gradient:

    Finished Epoch[ 1 of 8]: [Training] ce = 0.48500498 * 36004; errs = 6.974% * 36004
    Finished Epoch[ 2 of 8]: [Training] ce = 0.09061031 * 36016; errs = 1.835% * 36016
    Finished Epoch[ 3 of 8]: [Training] ce = 0.02989822 * 35987; errs = 0.709% * 35987
    Finished Epoch[ 4 of 8]: [Training] ce = 0.02527217 * 36001; errs = 0.636% * 36001
    Finished Epoch[ 5 of 8]: [Training] ce = 0.01231129 * 36003; errs = 0.328% * 36003
    Finished Epoch[ 6 of 8]: [Training] ce = 0.01385517 * 35993; errs = 0.361% * 35993
    Finished Epoch[ 7 of 8]: [Training] ce = 0.00828492 * 36003; errs = 0.225% * 36003
    Finished Epoch[ 8 of 8]: [Training] ce = 0.00726401 * 36000; errs = 0.228% * 36000

    Final Results: Minibatch[1-1]: errs = 2.003% * 10984; ce = 0.13619264 * 10984; perplexity = 1.14590262

Works like a charm! This model achieves 2%, the same accuracy like the lookahead model above.
This model has 40% less parameters than the lookahead one. However, if you look closely
at the complete log output, you may find that the lookahead one trained nearly twice as fast.
This is because the lookahead model has both less horizontal dependencies (one instead of two
recurrences) and larger matrix products, and can thus achieve higher parallelism.

Please see the solution [here](#solution-3-adding-batchnormalization).

### Task 4: Intent Classification

Lastly, 


The Residual Net (https://arxiv.org/pdf/1512.03385v1.pdf) is a modified
deep network structure where layers, instead of learning
a mapping from input to output, learn a correction term.

To get started, please modify the previous configuration. First, please replace the model function `model(features)` with this one:

```
        MyConvBNReLU (x, dim, initValueScale, stride) =
        {
            c = ConvolutionalLayer {dim, (3:3), pad = true, stride = (stride:stride), bias = false,
                                    init = "gaussian", initValueScale = initValueScale} (x)
            b = BatchNormalizationLayer {spatialRank = 2, normalizationTimeConstant = 4096} (c)
            r = ReLU (b)
        }.r
        ResNetNode (x, dim) =
        {
            c1 = MyConvBNReLU (x,  dim, 7.07, 1)
            c2 = MyConvBNReLU (c1, dim, 7.07, 1)
        }.c2
        ResNetIncNode (x, dim) =
        {
            ResNetResample (x, dim) =  # sub-sample and pad: [W x H x dim/2] --> [W/2 x H/2 x dim]
            {
                x2 = MaxPoolingLayer {(1:1), stride = (2:2)} (x)  # sub-sample by 2
                pad = ConstantTensor (0, (1:1:dim/2))             # pad with zeroes
                p = Splice ((x2 : pad), axis = 3)
            }.p
            px = ResNetResample (x, dim)  # sub-sample but double the dims
            b = BatchNormalizationLayer {spatialRank = 2, normalizationTimeConstant = 4096} (px)
            r = ReLU (b)
        }.r
        model (features) =
        {
            conv1 = MyConvBNReLU (features, 16, 0.26, 1)
            rn1   = ResNetNode (ResNetNode (ResNetNode (conv1, 16), 16), 16)

            rn2_1 = ResNetIncNode (rn1, 32)
            rn2   = ResNetNode (ResNetNode (rn2_1, 32), 32)

            rn3_1 = ResNetIncNode (rn2, 64)
            rn3   = ResNetNode (ResNetNode (rn3_1, 64), 64)

            pool = AveragePoolingLayer {(8:8)} (rn3)

            z = LinearLayer {labelDim, init = "gaussian", initValueScale = 0.4} (pool)
        }.z
```

and change the SGD configuration to:

    SGD = {
        epochSize = 50000

        maxEpochs = 160 ; minibatchSize = 128
        learningRatesPerSample = 0.0078125*80:0.00078125*40:0.000078125
        momentumAsTimeConstant = 1200
        L2RegWeight = 0.0001

        firstMBsToShowResult = 10 ; numMBsToShowResult = 500
    }

Your task is to modify `ResNetNode()` and `ResNetNodeInc()`. `ResNetNode()` shall implement this structure:

           |
           +--------------
           |              \
           V              |
      | conv, BN |        |
           |              |
           V              |
       | ReLU |           |
           |              |
           V              |
      | conv, BN |        |
           |              /
         | + |<-----------
           |
           V
       | ReLU |
           |
           V

whereas `ResNetNodeInc()` shall have this structure:

           |
           +--------------
           |              \
           V              |
      | conv, BN |        |
           |              |
           V              |
       | ReLU |           |
           |              |
           V              |
      | conv, BN |        |
           |              /
         | + |<-----------
           |
           V
       | ReLU |
           |
           V

Please confirm with the validation output in the log that you did it right.

This will take long to run to completion. The expected output will be similar to this:

    Finished Epoch[ 1 of 160]: [Training] ce = 1.57037109 * 50000; errs = 58.940% * 50000
    Finished Epoch[ 2 of 160]: [Training] ce = 1.06968234 * 50000; errs = 38.166% * 50000
    Finished Epoch[ 3 of 160]: [Training] ce = 0.85858969 * 50000; errs = 30.316% * 50000

whereas the incorrect model without the skip connections looks more like this:

    Finished Epoch[ 1 of 160]: [Training] ce = 1.72901219 * 50000; errs = 66.232% * 50000
    Finished Epoch[ 2 of 160]: [Training] ce = 1.30180430 * 50000; errs = 47.424% * 50000
    Finished Epoch[ 3 of 160]: [Training] ce = 1.04641961 * 50000; errs = 37.568% * 50000

Please see the solution [here](#solution-4-convert-to-residual-net).

### Task 5: Automatically Generating Many Layers

Lastly, the best-performing ResNet has 152 layers. Since it would be very tedious
and error prone to write 152 individual expressions, we will now modify the definition
to automatically generate a stack of `ResNetNode()`.

Your task is to write a function with this signature:

    ResNetNodeStack (x, dim, L)

where `L` denotes how many `ResNetNodes` should be stacked, so that we can
replace the expression for `rn1` above with a parameterized call:

    rn1   = ResNetNodeStack (conv1, 16, 3)  # 3 means 3 such nodes

and likewise for `rn2` and `rn3`.
The tools you will need are the *conditional* expression:

    z = if cond then x else y

and recursion.

This training will run for about half an our on a Titan-X.
If you did it right, early on the log will contain this message:

	Training 200410 parameters in 51 out of 51 parameter tensors and 112 nodes with gradient:

For reference, we include a pre-trained version of this model.
You can measure the error rate with this command:

	cntk  configFile=ImageHandsOn.ResNet.cntk  command=Eval

and should see a result like this one:

    Final Results: Minibatch[1-625]: errs = 8.400% * 10000; top5Errs = 0.290% * 10000

This error rate is very close to that reported in the original ResNet paper (https://arxiv.org/pdf/1512.03385v1.pdf, Table 6).

Please see the solution [here](#solution-5-automatically-generating-many-layers).

### Task 6: Parallel Training

Lastly, if you have multiple GPUs, CNTK allows you to parallelize the training using
MPI (Message-Passing Interface). Let us try that.

Please add the following line to the `SGD` block:

    SGD = {
        ...
        parallelTrain = {
            parallelizationMethod = "DataParallelSGD"
            parallelizationStartEpoch = 2
            dataParallelSGD = { gradientBits = 1 }
        }
    }

and then execute this command:

    mpiexec -np 4 cntk  configFile=ImageHandsOn.cntk  stderr=Models/log  parallelTrain=true

You should see a significant speed-up.

# What's Next?

This tutorial has practiced to take an existing configuration, and modifying it in specific ways:

* adding a predefined operation (dropout)
* extracting repetitive parts into reusable modules (functions)
* refactoring (to insert batch normalization)
* custom network structures (ResNet skip connection)
* parameterizing repetitive structures using recursion

and we have seen how to speed up the training by parallelization.

So where do we go from here?
You might already have discovered that the pattern used in these examples, which we call *graph-building* style,
can be quite error prone. Spot the error?

    model (features) =
    {
        l1 = ConvolutionalLayer {32, (5:5), pad = true, activation = ReLU,
                                 init = "gaussian", initValueScale = 0.0043} (featNorm)
        p1 = MaxPoolingLayer {(3:3), stride = (2:2)} (l1)
        l2 = ConvolutionalLayer {64, (5:5), pad = true, activation = ReLU,
                                 init = "gaussian", initValueScale = 1.414} (p1)
        p2 = MaxPoolingLayer {(3:3), stride = (2:2)} (l1)
        d1 = DenseLayer {64, activation = ReLU, init = "gaussian", initValueScale = 12} (p2)
        z  = LinearLayer {10, init = "gaussian", initValueScale = 1.5} (d1)
    }.z

A way to avoid this error is to use *function composition*. The following is an alternative,
more concise way of writing the same:

    model = Sequential (
        ConvolutionalLayer {32, (5:5), pad = true, activation = ReLU,
                            init = "gaussian", initValueScale = 0.0043} :
        MaxPoolingLayer {(3:3), stride = (2:2)} :
        ConvolutionalLayer {64, (5:5), pad = true, activation = ReLU,
                            init = "gaussian", initValueScale = 1.414} :
        MaxPoolingLayer {(3:3), stride = (2:2)} :
        DenseLayer {64, activation = ReLU, init = "gaussian", initValueScale = 12} :
        LinearLayer {10, init = "gaussian", initValueScale = 1.5} :
    )

This style will be introduced and used in the next hands-on tutorial,
[*Text Understanding with Recurrent Networks*](/Hands-On-Labs-Text-Understanding). 

# Solutions

### Solution 1: Adding Batch Normalization

The modified model function has this form:

        model = Sequential (
            EmbeddingLayer {embDim} :
            BatchNormalizationLayer {normalizationTimeConstant=2048} :  ##### added
            RecurrentLSTMLayer {hiddenDim, goBackwards=false} :
            BatchNormalizationLayer {normalizationTimeConstant=2048} :  ##### added
            DenseLayer {labelDim, initValueScale=7}
        )

### Solution 2: Add a Lookahead

Your lookahead-function could be defined like this:

        LookaheadLayer (x) = Splice (x : FutureValue (0, x, defaultHiddenActivation=0))

and it would be inserted into the model like this:

        model = Sequential (
            EmbeddingLayer {embDim} :
            LookaheadLayer :                   ##### added
            BatchNormalizationLayer {normalizationTimeConstant=2048} :
            RecurrentLSTMLayer {hiddenDim, goBackwards=false} :
            BatchNormalizationLayer {normalizationTimeConstant=2048} :
            DenseLayer {labelDim, initValueScale=7}
        )

### Solution 3: Bidirectional Recurrent Model

The bidirectional recurrent layer could be written like this:

        BiRecurrentLSTMLayer {outDim} = {
            F = RecurrentLSTMLayer {outDim, goBackwards=false}
            G = RecurrentLSTMLayer {outDim, goBackwards=true}
            apply (x) = Splice (F(x):G(x))
        }.apply

and then used like this:

        hiddenDim = 150      ##### changed from 300 to 150

        model = Sequential (
            EmbeddingLayer {embDim} :
            ###LookaheadLayer :                   ##### removed
            BatchNormalizationLayer {normalizationTimeConstant=2048} :
            BiRecurrentLSTMLayer {hiddenDim} :
            BatchNormalizationLayer {normalizationTimeConstant=2048} :
            DenseLayer {labelDim, initValueScale=7}
        )






Modify `MyLayer()`:

    MyLayer (x, dim, initValueScale) =
    {
        c = ConvolutionalLayer {dim, (5:5), pad = true,  ##### no activation=ReLU
                                init = "gaussian", initValueScale = initValueScale} (x)
        b = BatchNormalizationLayer {spatialRank = 2} (c)
        r = ReLU (b)   ##### now called explicitly
        p = MaxPoolingLayer {(3:3), stride = (2:2)} (r)
    }.p

and use it. Also insert batch normalization before `z`: 

    d1 = DenseLayer {64, init = "gaussian", initValueScale = 12} (p3)
    d1_bnr = ReLU (BatchNormalizationLayer {} (d1))  ##### added BN and explicit ReLU
    d1_d = Dropout (d1_bnr)                          ##### d1 -> d1_bnr
    z  = LinearLayer {10, init = "gaussian", initValueScale = 1.5} (d1_d)

And update these parameters in the SGD section:

    SGD = {
        ....
        learningRatesPerSample = 0.00046875*7:0.00015625*10:0.000046875*10:0.000015625
        momentumAsTimeConstant = 0
        L2RegWeight = 0
        ...
    }

### Solution 4: Intent Classification

The correct implementations for `ResNetNode()` and `ResNetNodeInc()` are:

    MyConvBN (x, dim, initValueScale, stride) =  ##### version without ReLU
    {
        c = ConvolutionalLayer {dim, (3:3), pad = true, stride = (stride:stride), bias = false,
                                init = "gaussian", initValueScale = initValueScale} (x)
        b = BatchNormalizationLayer {spatialRank = 2, normalizationTimeConstant = 4096} (c)
    }.b
    ResNetNode (x, dim) =
    {
        c1 = MyConvBNReLU (x,  dim, 7.07, 1)
        c2 = MyConvBN     (c1, dim, 7.07, 1)  ##### split off ReLU
        r = ReLU (x + c2)
    }.r
    ResNetIncNode (x, dim) =
    {
        c1 = MyConvBNReLU (x,  dim, 7.07, 2)
        c2 = MyConvBN     (c1, dim, 7.07, 1)

        ResNetResample (x, dim) =  # sub-sample and pad: [W x H x dim/2] --> [W/2 x H/2 x dim]
        {
            x2 = MaxPoolingLayer {(1:1), stride = (2:2)} (x)  # sub-sample by 2
            pad = ConstantTensor (0, (1:1:dim/2))             # pad with zeroes
            p = Splice ((x2 : pad), axis = 3)
        }.p

        px = ResNetResample (x, dim)
        b = BatchNormalizationLayer {spatialRank = 2, normalizationTimeConstant = 4096} (px)

        r = ReLU (b + c2)
    }.r

### Solution 5: Automatically Generating Many Layers

This is the implementation:

    ResNetNodeStack (x, dim, L) =
    {
        r = if L == 0
            then x
            else ResNetNode (ResNetNodeStack (x, dim, L-1), dim)
    }.r

or, shorter:

    ResNetNodeStack (x, dim, L) =
        if L == 0
        then x
        else ResNetNode (ResNetNodeStack (x, dim, L-1), dim)

You also need to modify your model function:

    conv1 = MyConvBNReLU (features, 16, 0.26, 1)
    rn1   = ResNetNodeStack (conv1, 16, 3)  ##### replaced

    rn2_1 = ResNetIncNode (rn1, 32)
    rn2   = ResNetNodeStack (rn2_1, 32, 2)  ##### replaced

    rn3_1 = ResNetIncNode (rn2, 64)
    rn3   = ResNetNodeStack (rn3_1, 64, 2)  ##### replaced
