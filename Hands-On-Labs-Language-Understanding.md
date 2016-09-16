Note that this tutorial requires the latest master version, or the upcoming CNTK 1.7 which will be released soon.
An intermediate binary download can be found in the [instructions for the KDD CNTK Hands-On Tutorial](https://github.com/Microsoft/CNTK/wiki/KDD-2016-Tutorial) that
this tutorial was originally designed for.

# Hands-On Lab: Language Understanding with Recurrent Networks

This hands-on lab shows how to implement a recurrent network to process text,
for the Air Travel Information Services (ATIS) tasks of slot tagging and intent classification.
We will start with a straight-forward embedding followed by a recurrent LSTM.
We will then extend it to include neighbor words and run bidirectionally.
Lastly, we will turn this system into an intent classifier.  

The techniques you will practice include:

* model description by composing layer blocks instead of writing formulas
* creating your own layer block
* variables with different sequence lengths in the same network
* parallel training

We assume that you are familiar with basics of deep learning, and these specific concepts:

* recurrent networks ([Wikipedia page](https://en.wikipedia.org/wiki/Recurrent_neural_network))
* text embedding ([Wikipedia page](https://en.wikipedia.org/wiki/Word_embedding))

### Prerequisites

We assume that you have already installed CNTK and can run the CNTK command.
This tutorial will be given at KDD 2016 and requires a recent build,
please [see here](./CNTK-Binary-Download-and-Configuration) for setup instructions.
After end of August 2016, you can just download the standard CNTK binary,  [see here](./CNTK-Binary-Download-and-Configuration) for setup instructions.

Next, please download a ZIP archive (about 12 MB): Click on [this link](https://github.com/Microsoft/CNTK/blob/fseide/kdd/Tutorials/CNTK_HandsOn_KDD2016.zip),
and then on the Download button.
The archive contains the files for this tutorial. Please the archive
and set your working directory to `SLUHandsOn`.
The files you will be working with are:

* [`SLUHandsOn.cntk`](https://github.com/Microsoft/CNTK/blob/master/Tutorials/SLUHandsOn/SLUHandsOn.cntk): The CNTK configuration file we will introduce below and work with.
* [`slu.forward.nobn.cmf`](https://github.com/Microsoft/CNTK/blob/master/Tutorials/SLUHandsOn/slu.forward.nobn.cmf), [`slu.forward.cmf`](https://github.com/Microsoft/CNTK/blob/master/Tutorials/SLUHandsOn/slu.forward.cmf), [`slu.forward.lookahead.cmf`](https://github.com/Microsoft/CNTK/blob/master/Tutorials/SLUHandsOn/slu.forward.lookahead.cmf), and [`slu.forward.backward.cmf`](https://github.com/Microsoft/CNTK/blob/master/Tutorials/SLUHandsOn/slu.forward.backward.cmf): Pre-trained models that are the result of the respective
configurations we are developing throughout this tutorial.
* `atis.train.ctf` and `atis.test.ctf`: The training and test corpus,
already converted to CNTK Text Format (CTF).

Lastly, we strongly recommend to run this on a machine with a capable CUDA-compatible GPU.
Deep learning without GPUs is not fun.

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

This file has 7 columns:

* a sequence id (19). There are 11 entries with this sequence id. This means that sequence 19 consists
of 11 tokens;
* column `S0`, which contains numeric word indices;
* a comment column denoted by `#`, to allow a human reader to know what the numeric word index stands for;
Comment columns are ignored by the system. `BOS` and `EOS` are special words
to denote beginning and end of sentence, respectively;
* column `S1` is an intent label, which we will only use in the last part of the tutorial;
* another comment column that shows the human-readable label of the numeric intent index;
* column `S2` is the slot label, represented as a numeric index; and
* another comment column that shows the human-readable label of the numeric label index.

The task of the neural network is to look at the query (column `S0`) and predict the
slot label (column `S2`).
As you can see, each word in the input gets assigned either an empty label `O`
or a slot label that begins with `B-` for the first word, and with `I-` for any
additional consecutive word that belongs to the same slot.

The model we will use is a recurrent model consisting of an embedding layer,
a recurrent LSTM cell, and a dense layer to compute the posterior probabilities:


    slot label   "O"        "O"        "O"        "O"  "B-fromloc.city_name"
                  ^          ^          ^          ^          ^
                  |          |          |          |          |
              +-------+  +-------+  +-------+  +-------+  +-------+
              | Dense |  | Dense |  | Dense |  | Dense |  | Dense |  ...
              +-------+  +-------+  +-------+  +-------+  +-------+
                  ^          ^          ^          ^          ^
                  |          |          |          |          |
              +------+   +------+   +------+   +------+   +------+   
         0 -->| LSTM |-->| LSTM |-->| LSTM |-->| LSTM |-->| LSTM |-->...
              +------+   +------+   +------+   +------+   +------+   
                  ^          ^          ^          ^          ^
                  |          |          |          |          |
              +-------+  +-------+  +-------+  +-------+  +-------+
              | Embed |  | Embed |  | Embed |  | Embed |  | Embed |  ...
              +-------+  +-------+  +-------+  +-------+  +-------+
                  ^          ^          ^          ^          ^
                  |          |          |          |          |
    w      ------>+--------->+--------->+--------->+--------->+------... 
                 BOS      "show"    "flights"    "from"   "burbank"

Or, as a CNTK network description. Please have a quick look and match it with the description above:

        model = Sequential (
            EmbeddingLayer {150} :
            RecurrentLSTMLayer {300} :
            DenseLayer {labelDim}
        )

Descriptions of these functions can be found at: [`Sequential()`](./Sequential), [`EmbeddingLayer{}`](./Layers-Reference#embeddinglayer), [`RecurrentLSTMLayer{}`](./Layers-Reference#recurrentlstmlayer-recurrentlstmlayerstack),
and [`DenseLayer{}`](./LayersReference#denselayer-linearlayer)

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
        # TODO: adapt _Solution files and web site to changed the random-init defaults. Also test Embedding and LSTM
        inputDim = $vocabSize$
        labelDim = $numLabels$
        embDim = 150
        hiddenDim = 300

        model = Sequential (
            EmbeddingLayer {embDim} :                                # embedding
            RecurrentLSTMLayer {hiddenDim, goBackwards=false} :      # LSTM
            DenseLayer {labelDim, init='uniform', initValueScale=7}  # output layer
        )

        # features
        query      = Input {inputDim}
        slotLabels = Input {labelDim}

        # model application
        z = model (query)

        # loss and metric
        ce   = CrossEntropyWithSoftmax (slotLabels, z)
        errs = ClassificationError     (slotLabels, z)

        featureNodes    = (query)
        labelNodes      = (slotLabels)
        criterionNodes  = (ce)
        evaluationNodes = (errs)
        outputNodes     = (z)
    }

    SGD = {
        maxEpochs = 8 ; epochSize = 36000

        minibatchSize = 70

        learningRatesPerSample = 0.003*2:0.0015*12:0.0003
        gradUpdateType = "fsAdaGrad"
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

### A Brief Look at Data and Data Reading

We already looked at the data.
But how do you generate this format?
For reading text, this tutorial uses the `CNTKTextFormatReader`. It expects the input data to be
of a specific format, which is described [here](./CNTKTextFormat-Reader).

For this tutorial, we created the corpora by two steps:
* convert the raw data into a plain text file that contains of TAB-separated columns of space-separated text. For example:

  ```
  BOS show flights from burbank to st. louis on monday EOS (TAB) flight (TAB) O O O O B-fromloc.city_name O B-toloc.city_name I-toloc.city_name O B-depart_date.day_name O
  ````

  This is meant to be compatible with the output of the `paste` command.
* convert it to CNTK Text Format (CTF) with the following command:

  ```
  python Scripts/txt2ctf.py --map query.wl intent.wl slots.wl --annotated True --input atis.test.txt --output atis.test.ctf
  ```

  where the three `.wl` files give the vocabulary as plain text files, one line per word.

In these CTFG files, our columns are labeled `S0`, `S1`, and `S2`.
These are connected to the actual network inputs by the corresponding lines in the reader definition:

    input = {
        query        = { alias = "S0" ; dim = $vocabSize$ ;  format = "sparse" }
        intentLabels = { alias = "S1" ; dim = $numIntents$ ; format = "sparse" }
        slotLabels   = { alias = "S2" ; dim = $numLabels$ ;  format = "sparse" }
    }

### Running it

You can find the above configuration file under the name `SLUHandsOn.cntk` in the working folder.
To run it,
please execute the above configuration by this command:

    cntk  configFile=SLUHandsOn.cntk

This will execute our configuration, beginning with model training
as defined in the section we named `TrainTagger`.
After a somewhat chatty initial log output, you will soon see this:

    Training 721479 parameters in 6 parameter tensors.

followed by output like this:

    Finished Epoch[ 1 of 8]: [Training] ce = 0.57958386 * 36007; errs = 11.395% * 36007
    Finished Epoch[ 2 of 8]: [Training] ce = 0.18913803 * 36001; errs = 4.197% * 36001
    Finished Epoch[ 3 of 8]: [Training] ce = 0.10371572 * 36005; errs = 2.264% * 36005
    Finished Epoch[ 4 of 8]: [Training] ce = 0.08458400 * 35997; errs = 1.895% * 35997
    Finished Epoch[ 5 of 8]: [Training] ce = 0.05965896 * 36000; errs = 1.442% * 36000
    Finished Epoch[ 6 of 8]: [Training] ce = 0.05522761 * 35999; errs = 1.333% * 35999
    Finished Epoch[ 7 of 8]: [Training] ce = 0.05093294 * 35997; errs = 1.267% * 35997
    Finished Epoch[ 8 of 8]: [Training] ce = 0.03992263 * 36018; errs = 1.013% * 36018

This shows how learning proceeds over epochs (passes through the data).
For example, after two epochs, the cross-entropy criterion, which we had named `ce` in
the configuration file, has reached 0.189 as measured on the 36001 samples of this epoch,
and that the error rate is 4.197% on those same 36016 training samples.

The 36001 comes from the fact that our configuration defined the epoch size as 36000.
The epoch size is the number of samples--counted as *word tokens*, not sentences--to
process between model checkpoints.
Since the sentences have varying length and do not necessarily sum up to
multiples of precisely 36000 words, you will see some small variation.

Once the training has completed (a little less than 2 minutes on a Titan-X or a Surface Book),
CNTK will proceed with the `EvalTagger` action

    Final Results: Minibatch[1-1]: errs = 2.476% * 10984; ce = 0.12464432 * 10984; perplexity = 1.13274549

I.e., on our testing set, slot labels have been predicted with an error rate of 2.5%.
Not at all bad, for such a simple system!

On a CPU-only machine, it can be 4 or more times slower.
To make sure early that the system is progressing,
you can enable tracing to see partial results, which should appear reasonably quickly:

    cntk  configFile=SLUHandsOn.cntk  traceLevel=1

    Epoch[ 1 of 8]-Minibatch[   1-   1, 0.19%]: ce = 4.87679553 * 67; errs = 100.000% * 67
    Epoch[ 1 of 8]-Minibatch[   2-   2, 0.39%]: ce = 4.78424363 * 63; errs = 52.381% * 63
    Epoch[ 1 of 8]-Minibatch[   3-   3, 0.58%]: ce = 4.61027976 * 68; errs = 29.412% * 68
    ...

If you do not want to wait until this finishes, you can run an intermediate model, e.g.

    cntk  configFile=SLUHandsOn.cntk  command=TestTagger  modelPath=Models/slu.cmf.4
    Final Results: Minibatch[1-1]: errs = 3.086% * 10984; ce = 0.15014542 * 10984; perplexity = 1.16200321

or test our pre-trained model as well, which you can find in the working folder:

    cntk  configFile=SLUHandsOn.cntk  command=TestTagger  modelPath=slu.forward.nobn.cmf
    Final Results: Minibatch[1-1]: errs = 2.476% * 10984; ce = 0.12464432 * 10984; perplexity = 1.13274549

## Modifying the Model

In the following, you will be given tasks to practice modifying CNTK configurations.
The solutions are given at the end of this document... but please try without!

### A Word About [`Sequential()`](./Sequential)

Before jumping to the tasks, let's have a look again at the model we just ran.
The model is described in what we call *function-composition style*.

        model = Sequential (
            EmbeddingLayer {embDim} :                            # embedding
            RecurrentLSTMLayer {hiddenDim, goBackwards=false} :  # LSTM
            DenseLayer {labelDim, initValueScale=7}              # output layer
        )

where the colon (`:`) is BrainScript's syntax of expressing arrays. For example,
`(F:G:H)` is an array with three elements, `F`, `G`, and `H`.

You may be familiar with the "sequential" notation from other neural-network toolkits.
If not,
[`Sequential()`](./Sequential) is a powerful operation that,
in a nutshell, allows to compactly express a very common situation in neural networks
where an input is processed by propagating it through a progression of layers.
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

Coming back to our model at hand, the `Sequential` expression simply
says that our model has this form:

         +-----------+   +----------------+   +------------+
    x -->| Embedding |-->| Recurrent LSTM |-->| DenseLayer |--> y
         +-----------+   +----------------+   +------------+
 
### Task 1: Add Batch Normalization

We now want to add new layers to the model, specifically batch normalization.

Batch normalization is a popular technique for speeding up convergence.
It is often used for image-processing setups, for example our other [hands-on lab on image
recognition](./Hands-On-Labs-Image-Recognition).
But could it work for recurrent models, too?
  
So your task will be to insert batch-normalization layers before and after the recurrent LSTM layer.
If you have completed the [hands-on labs on image processing](./Hands-On-Labs-Image-Recognition),
you may remember that the [batch-normalization layer](./Layers-Reference#batchnormalizationlayer-layernormalizationlayer-stabilizerlayer) has this form:

    BatchNormalizationLayer {normalizationTimeConstant=2048}

(this time-constant parameter is important for test accuracy).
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

Please see the solution [here](#solution-1-adding-batch-normalization).

### Task 2: Add a Lookahead 

Our recurrent model suffers from a structural deficit:
Since the recurrence runs from left to right, the decision for a slot label
has no information about upcoming words. The model is a bit lopsided.
Your task will be to modify the model such that
the input to the recurrence consists not only of the current word, but also of the next one
(lookahead).

Your solution should be in function-composition style.
Hence, you will need to write a BrainScript function that does the following:

* accept one input argument;
* compute the immediate "future value" of this input using the `FutureValue()` function (use this specific form: `FutureValue (0, input, defaultHiddenActivation=0)`); and
* concatenate the two into a vector of twice the embedding dimension using `Splice()` (use this form: Splice `(x:y)`)

and then insert this function into the `Sequence()` between the embedding and the recurrent layer.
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

Aha, knowledge of future words help. So instead of a one-word lookahead,
why not look ahead until all the way to the end of the sentence, through a backward recurrence?
Let us create a bidirectional model!

Your task is to implement a new layer that
performs both a forward and a backward recursion over the data, and
concatenates the output vectors.

Note, however, that this differs from the previous task in that
the bidirectional layer contains learnable model parameters.
In function-composition style,
the pattern to implement a layer with model parameters is to write a *factory function*
that creates a *function object*.

A function object, also known as *functor*, is an object that is both a function and an object.
Which means nothing else that it contains data yet still can be invoked as if it was a function.

For example, `LinearLayer{outDim}` is a factory function that returns a function object that contains
a weight matrix `W`, a bias `b`, and another function to compute `W * input + b`.
E.g. saying `LinearLayer{1024}` will create this function object, which can then be used
like any other function, also immediately: `LinearLayer{1024}(x)`. 

Confused? Let's take an example: Let us implement a new layer that combines
a linear layer with a subsequent batch normalization. 
To allow function composition, the layer needs to be realized as a factory function,
which could look like this:

    LinearLayerWithBN {outDim} = {
        F = LinearLayer {outDim}
        G = BatchNormalization {normalizationTimeConstant=2048}
        apply (x) = G(F(x))
    }.apply

Invoking this factory function will first create a record (indicated by `{...}`) with three members: `F`, `G`,
and `apply`. In this example, `F` and `G` are function objects themselves, and `apply` is the function
to be applied to the data.
Appending `.apply` to this expression means what `.x` always means in BrainScript, to
access a record member. Thus, e.g. calling `LinearLayerWithBN{1024}` will
create an object containing a linear-layer function object called `F`, a batch-normalization function object `G`,
and `apply` which is the function that implements the actual operation of this layer
using `F` and `G`. It will then return `apply`. To the outside, `apply()` looks and behaves
like a function. Under the hood, however, `apply()` will hold on to the record it belongs to,
and thus retain access to its specific instances of `F` and `G`.

Now back to our task at hand. You will now need to create a factory function,
very much like the example above.
You shall create a factory function
that creates two recurrent layer instances (one forward, one backward), and then defines an `apply (x)` function
which applies both layer instances to the same `x` and concatenate the two results.

Allright, give it a try! To know how to realize a backward recursion in CNTK,
please take a hint from how the forward recursion is done.
Please also do the following:
* remove the one-word lookahead you added in the previous
task, which we aim to replace; and
* change the `hiddenDim` parameter from 300 to 150, to keep the total number of model parameters
limited.

Running this model successfully will produce the following output:

    Training 543279 parameters in 37 out of 37 parameter tensors and 110 nodes with gradient:

    Finished Epoch[ 1 of 8]: [Training] ce = 0.48500498 * 36004; errs = 6.974% * 36004
    Finished Epoch[ 2 of 8]: [Training] ce = 0.09061031 * 36016; errs = 1.835% * 36016
    Finished Epoch[ 3 of 8]: [Training] ce = 0.02989822 * 35987; errs = 0.709% * 35987
    Finished Epoch[ 4 of 8]: [Training] ce = 0.02527217 * 36001; errs = 0.636% * 36001
    Finished Epoch[ 5 of 8]: [Training] ce = 0.01231129 * 36003; errs = 0.328% * 36003
    Finished Epoch[ 6 of 8]: [Training] ce = 0.01385517 * 35993; errs = 0.361% * 35993
    Finished Epoch[ 7 of 8]: [Training] ce = 0.00828492 * 36003; errs = 0.225% * 36003
    Finished Epoch[ 8 of 8]: [Training] ce = 0.00726401 * 36000; errs = 0.228% * 36000

    Final Results: Minibatch[1-1]: errs = 2.003% * 10984; ce = 0.13619264 * 10984; perplexity = 1.14590262

Works like a charm! This model achieves 2%, very close to the lookahead model above.
The bidirectional model has 40% less parameters than the lookahead one. However, if you go back and look closely
at the complete log output (not shown on this web page), you may find that the lookahead one trained nearly twice as fast.
This is because the lookahead model has both less horizontal dependencies (one instead of two
recurrences) and larger matrix products, and can thus achieve higher parallelism.

Please see the solution [here](#solution-3-bidirectional-recurrent-model).

### Task 4: Intent Classification

It turns out that the model we constructed so far can easily be turned into
an intent classifier.
Remember that our data file contained this additional column called `S1`.
This column contains a single label per sentence, indicating the query's intent
of finding information about topics such as `airport` or `airfare`.

The task of classifying an entire sequence into a single label is called
*sequence classification*.
Our sequence classifier will be implemented as a recurrent LSTM (we already have that)
of which we take its hidden state of its *final step*.
This gives us a single vector for each sequence.
This vector is then fed into a dense layer for softmax classification.

CNTK has an operation to extract the last state from a sequence, called `BS.Sequences.Last()`.
This operation honors the fact that the same minibatch may contain sequences
of very different lengths, and that they are arranged in memory in a packed format.
Likewise, for backward recursion, we can use `BS.Sequences.First()`.

Your task is to modify the bidirectional network from Task 3 such that the last frame is extracted
from the forward recursion, and the first frame is extracted from the backward recursion,
and the two vectors are concatenated. The concatenated vector (sometimes called a *thought vector*)
shall then be the input of the dense layer.

Also, you must change the label from the slot to the intent label:
Just rename the input variable (`slotLabels`) to instead match
the name that is used in the reader section for the intent labels,
and also match the dimension.

Please try the modification. If you do it right, you will, however, be confronted
with a vexing error message, and a long one at that:

    EXCEPTION occurred: Dynamic axis layout '*' is shared between inputs 'intentLabels'
    and 'query', but layouts generated from the input data are incompatible on this axis.
    Are you using different sequence lengths? Did you consider adding a DynamicAxis()
    to the Input nodes?

"Are you using different sequence lengths?" Oh yes! The query and the intent label do--the intent label
is only one single token per query. It is a sequence of 1 element! So how to fix this?

CNTK allows different variables in the network to have different sequence lengths.
You can think of the sequence length as an additional, symbolic tensor dimension.
Variables of the same length share the same symbolic length dimension.
If two variables have different lengths, this must be explicitly declared,
otherwise CNTK will assume that all variables share the same symbolic length.

This is done by creating a new *dynamic axis* object and associating it with one of the inputs, as follows:

        n = DynamicAxis()
        query = Input {inputDim, dynamicAxis=n}

CNTK has a default axis. As you might guess from the exception above, its name is '*'.  
Hence, you only need to declare one new axis;
the other Input (`intentLabels`) will continue to use the default axis.

Now we should be good to run, and see the following output:

    Training 512276 parameters in 37 out of 37 parameter tensors and 124 nodes with gradient:

    Finished Epoch[ 1 of 8]: [Training] ce = 1.47321729 * 2691; errs = 25.975% * 2691
    Finished Epoch[ 2 of 8]: [Training] ce = 0.34994606 * 2696; errs = 7.493% * 2696
    Finished Epoch[ 3 of 8]: [Training] ce = 0.13983371 * 2693; errs = 3.565% * 2693
    Finished Epoch[ 4 of 8]: [Training] ce = 0.10636308 * 2684; errs = 3.092% * 2684
    Finished Epoch[ 5 of 8]: [Training] ce = 0.05039240 * 2707; errs = 1.256% * 2707
    Finished Epoch[ 6 of 8]: [Training] ce = 0.06625748 * 2673; errs = 1.646% * 2673
    Finished Epoch[ 7 of 8]: [Training] ce = 0.04486223 * 2709; errs = 1.255% * 2709
    Finished Epoch[ 8 of 8]: [Training] ce = 0.03789191 * 2669; errs = 1.049% * 2669

    Final Results: Minibatch[1-1]: errs = 5.711% * 893; ce = 0.41151782 * 893; perplexity = 1.50910660

Without much effort, we have achieved an error rate of 5.7%. Very nice for a first shot
(although not quite state of the art on this task, which is at 3%).

You may notice one thing though: The number of samples per epoch is now around 2700.
This is because this is the number of label samples, of which we now only have one
per sentence. We have a greatly reduced number of supervision signals in this task.
This should encourage us to try to increase the minibatch size.
Let's try 800 instead of 70:

	Finished Epoch[ 1 of 8]: [Training] ce = 1.85693015 * 2691; errs = 27.611% * 2691
	Finished Epoch[ 2 of 8]: [Training] ce = 0.38242514 * 2696; errs = 6.046% * 2696
	Finished Epoch[ 3 of 8]: [Training] ce = 0.05882830 * 2693; errs = 1.671% * 2693
	Finished Epoch[ 4 of 8]: [Training] ce = 0.06075880 * 2684; errs = 1.379% * 2684
	Finished Epoch[ 5 of 8]: [Training] ce = 0.02740610 * 2707; errs = 0.665% * 2707
	Finished Epoch[ 6 of 8]: [Training] ce = 0.02347177 * 2673; errs = 0.599% * 2673
	Finished Epoch[ 7 of 8]: [Training] ce = 0.02090993 * 2709; errs = 0.591% * 2709
	Finished Epoch[ 8 of 8]: [Training] ce = 0.00895618 * 2669; errs = 0.187% * 2669

This system learns much better! The resulting error rate is higher, though:

	Final Results: Minibatch[1-1]: errs = 6.047% * 893; ce = 0.41000530 * 893; perplexity = 1.50682577

but this difference actually corresponds to 3 errors, which is not significant.

Please see the solution [here](#solution-4-intent-classification).

### Task 5: Parallel Training

Lastly, if you have multiple GPUs, CNTK allows you to parallelize the training using
MPI (Message-Passing Interface).
This model is too small to expect any speed-up; parallelizing such a small model
will severely underutilize available GPUs.
Nevertheless, let us go through the motions, so that you know how to do it
once you move on to real-world workloads.

Please add the following lines to the `SGD` block:

    SGD = {
        ...
        parallelTrain = {
            parallelizationMethod = "DataParallelSGD"
            parallelizationStartEpoch = 2
            distributedMBReading = true
            dataParallelSGD = { gradientBits = 1 }
        }
    }

and then execute this command:

    mpiexec -np 4 cntk  configFile=SLUHandsOn.cntk  stderr=Models/log  parallelTrain=true  command=TrainTagger

This will run the training on 4 GPUs using the 1-bit SGD algorithm.
Its approximation did not hurt accuracy: 
The error rate is back to 5.711% (please run the `TestTagger` action separately on a single GPU).

# Conclusion

This tutorial has introduced function-composition style as a compact means of representing networks.
Many neural-network types are suitable for representing them this way,
which is a more direct and less error-prone translation of a graph into a network description.

This tutorial practiced to take an existing configuration in function-composition style,
and modifying it in specific ways:

* adding a layer (from our gallery of predefined layers)
* defining and using a function 
* defining and using a layer factory function

The tutorial also discussed handling of multiple time dimensions,
and we have seen how to parallelize the training.

# Solutions

Below are the solutions to the tasks above. Hey, no cheating!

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

### Solution 4: Intent Classification

Reduce the sequences to the last/first hidden of the recurrent layer: 

            apply (x) = Splice (BS.Sequences.Last(F(x)):BS.Sequences.First(G(x)))
            ##### added Last() and First() calls ^^^


Change the label input from slot to intent:

        intentDim = $numIntents$    ###### name change
        ...
            DenseLayer {intentDim, initValueScale=7}     ##### different dimension
        ...
        intentLabels = Input {intentDim}
        ...
        ce   = CrossEntropyWithSoftmax (intentLabels, z)
        errs = ErrorPrediction         (intentLabels, z)
        ...
        labelNodes      = (intentLabels)

Use a new dynamic axis:

        n = DynamicAxis()                               ##### added
        query        = Input {inputDim, dynamicAxis=n}  ##### use dynamic axis

# Acknowledgment

We would like to thank Derek Liu for preparing the basis of this tutorial.
