## Linux binary installation with scripts

This page will walk you through the process of installing the Microsoft Cognitive Toolkit (CNTK)
based on a binary distribution we have prepared and you can download from our website. It is an easy way
to get you up-and-running quickly. 

>Note: You can find an overview about all the available installation options for CNTK on [this page]
(./Setup-CNTK-on-your-machine).

We will install the CNTK binaries, the CNTK prerequisites, and create a new Python 3.4 environment 
on your computer. The changes are as much localized as possible to not impact any other installed
software.

Please follow the steps below to install the binaries. The installation script will additionally download the necessary dependencies 
and clone the CNTK repository, so an Internet connection is required when running the script.

The script was tested on Ubuntu 14.04 and 16.04 *only*. It will generate a warning about possible failures if run on any other platform.

**Step 1**: Download the appropriate binary package from [CNTK Releases page](https://github.com/Microsoft/CNTK/releases). Unpack the tar.

Note: Choose a GPU binary download *only* if your machine has an NVidia GPU.

**Step 2**: Run bash Installation script

Below we assume that you have unpacked the CNTK Binary package to `/home/username`. 

- Run:
  ```
  cd /home/username/cntk/Scripts/linux
  ./install-cntk.sh
  ```
 
The script will download some installation packages from remote locations. Expect that running it will take some time (expect at least 20 minutes on Ubuntu 16.04 and even more on Ubuntu 14.04 if none of the required pre-requisites are detected on your system).

By the end of the successful setup the script will inform you about the location of the CNTK Python environment script and of the location of CNTK BrainScript Examples and CNTK Python examples. 

- For **GPU Systems**: Please ensure that you have the [latest NVIDIA driver](http://www.nvidia.com/drivers)

**Step 3**: Verify the setup (Python)

- **Activate CNTK environment** by executing the command specified by the Installation script (see previous step). In our example it will be:
  ```
  source "/home/username/cntk/activate-cntk"
  ```

- **Run the examples** from inside the `[CNTK clone root]/bindings/python/examples` directory, to verify your installation. Run `python NumpyInterop/FeedForwardNet.py`. You should see the following output on the console:
  ```
  Minibatch[   1- 128]: loss = 0.564038 * 3200
  Minibatch[ 129- 256]: loss = 0.308571 * 3200
  Minibatch[ 257- 384]: loss = 0.295577 * 3200
  Minibatch[ 385- 512]: loss = 0.270765 * 3200
  Minibatch[ 513- 640]: loss = 0.252143 * 3200
  Minibatch[ 641- 768]: loss = 0.234520 * 3200
  Minibatch[ 769- 896]: loss = 0.231275 * 3200
  Minibatch[ 897-1024]: loss = 0.215522 * 3200
  Finished Epoch [1]: loss = 0.296552 * 25600
  error rate on an unseen minibatch 0.040000
  ```

- **Run the tutorials** by executing the following commands:
  ```
  cd /home/username/repos/CNTK/bindings/python/tutorials
  jupyter notebook
  ```
> This will spawn a browser with all available notebooks ready to be run. Should the notebooks fail to execute, run `conda install jupyter` from the activated CNTK environment `cntk-py34`.

**Step 4 (Optional)**: Verify the setup (BrainScript)

Perform the following command in the CNTK environment command prompt (see previous step):
```
cd /home/username/cntk/Examples/Other/Simple2d/Data/
cntk configFile=../Config/Simple.cntk makeMode=false command=Simple_Demo_Train
```
The last lines of the CNTK output on the console should look similar to this:
```
Epoch[10 of 10]-Minibatch[ 361- 370, 92.50%]: CrossEntropyWithSoftmax = 0.15039844 * 250; EvalClassificationError = 0.06800000 * 250; time = 0.0123s; samplesPerSecond = 20374.9
Epoch[10 of 10]-Minibatch[ 371- 380, 95.00%]: CrossEntropyWithSoftmax = 0.13989600 * 250; EvalClassificationError = 0.06800000 * 250; time = 0.0119s; samplesPerSecond = 21082.8
Epoch[10 of 10]-Minibatch[ 381- 390, 97.50%]: CrossEntropyWithSoftmax = 0.16218604 * 250; EvalClassificationError = 0.08400000 * 250; time = 0.0126s; samplesPerSecond = 19887.0
Epoch[10 of 10]-Minibatch[ 391- 400, 100.00%]: CrossEntropyWithSoftmax = 0.13712695 * 250; EvalClassificationError = 0.08400000 * 250; time = 0.0123s; samplesPerSecond = 20353.3
Finished Epoch[10 of 10]: [Training] CrossEntropyWithSoftmax = 0.15792653 * 10000; EvalClassificationError = 0.07570000 * 10000; totalSamplesSeen = 100000; learningRatePerSample = 0.0080000004; epochTime=0.540674s
SGD: Saving checkpoint model '../Output/Models/simple.dnn'

Action "train" complete.

COMPLETED.
```
If you have an NVidia GPU and installed a GPU build, you can also try this command:
```
cntk configFile=../Config/Simple.cntk makeMode=false command=Simple_Demo_Train deviceId=0
```
To validate that the GPU was being used, look for the following line in your output:
```
Model has 25 nodes. Using GPU 0.
```