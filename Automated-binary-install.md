## Binary installation with scripts

This page will walk you through the process of installing the Microsoft Cognitive Toolkit (CNTK)
based on a binary distribution we have prepared and you can download from our website. It is an easy way
to get you up-and-running quickly. 

We will install the CNTK binaries, the CNTK prerequisites, and create a new Python 3.4 environment 
on your computer. The changes are as much localized as possible to not impact any other installed
software.

Please follow the links for:

- [Windows](#installation-steps-for-windows)

- [Linux](#installation-steps-for-linux)


#### Installation steps for Windows

We will guide you through the installation from a precompiled binary download package of 
the Microsoft Cognitive Toolkit. You require a 64 bit Version of Windows. We have tested the Microsoft
Cognitive Toolkit on Windows 8.1, Windows 10 and Windows Server 2012 R2.

Once you have download and unpacked the precompiled package, you can run an install script that will
perform the following steps:
 - If required VS2012 Runtime and VS2013 Runtime will be installed
 - If required MSMPI will be installed
 - If required Git for Windows command-line tools will be installed and added to your path environment
 - CNTK source will be cloned from Git into the folder `c:\repos\cntk`
 - Anaconda3 will be installed into the folder `C:\local\Anaconda3-4.1.1-Windows-x86_64`
 - A CNTK-PY34 environment will be created in `C:\local\Anaconda3-4.1.1-Windows-x86_64\envs`
 - The CNTK Python module will be installed into the created CNTK-PY34 environment

Please follow these steps:

**Step 1: Download and prepare the Microsoft Cognitive Toolkit**

Download the appropriate binary package from [CNTK Releases page](https://github.com/Microsoft/CNTK/releases). 
The installation described on this page only works with the binary package. The
source code package, which is also available from the CNTK Release page, is NOT required.

Once you downloaded the package, for security reasons Windows might try to block execution of
any scripts contained in this package. It is easy to mark all the scripts contained in this 
package as secure:
 - Right-click on the downloaded .zip file, choose Properties, and, if near the bottom you see the 
 message "This file came from another computer and might be blocked to help protect this computer", click 
 the checkbox "Unblock" and press "OK".

After you followed the step above, you can now unpack the zip file into a local folder of your 
choice, although in the following text we will assume you unpacked the package into `c:\local`.

**Step 2 Prepare to run PowerShell scripts**

The prepared installation script is written for the Powershell environment. If you have never 
used Powershell before you need to allow script execution in Powershell:

- Open PowerShell with administrator privileges
  - Click on Windows Start
  - Search for Windows [PowerShell](https://cntk.ai/jup/v2doc/pswin-noadmin.png) (see below), Right click on the icon and select *Run as administrator*

<p style="text-align:center"><img src="https://cntk.ai/jup/v2doc/ps-with-admin.png", width=150></p>

- Type and run: `set-executionpolicy -executionpolicy unrestricted`. Upon being prompted, *select A*

<p style="text-align:center"><img src="https://cntk.ai/jup/v2doc/pswin-with-admin.png", width=600></p>

- Close the PowerShell window

**Step 3 Run the Powershell installation script**

Start a new Windows PowerShell application similar to the previous step, but don't start the 
new script 'as Administrator'

<p style="text-align:center"><img src="https://cntk.ai/jup/v2doc/pswin-noadmin.png", width=400></p>

As stated before, we assume you unpacked the ZIP-file containing the Microsoft Cognitive 
Toolkit in the folder `c:\local`. If you choose a different location, you will have to adjust
the input accordingly. 

In the Powershell window change your current directory into the location of the install script 
and start the installation script:
```
cd c:\local\cntk\Scripts\windows
.\install.ps1
```
The script will inspect your system and determine the pre-requisites which are missing. You will be 
notified about the proposed installation steps. At this point you are running in a **demo** mode -
NO changes to your system are being performed. 

If you are satisfied with the proposed changes, you can proceed to the actual installation. 
There are several command line options to the installation script, and `get-help .\install.ps1` will 
give you a list over the available option. At this point it is recommended to start the installation 
by adding the `-Execute` parameter:
```
.\install.ps1 -execute
```
The script will download needed components from the web, therefore a connection to the Internet is required.
It will execute these components, and according to the setting of UAC (User Account Control) on your 
system, you will be asked to acknowledge the execution.

Depending on the speed of your system, your Internet connection and the required components to install, the whole process 
can take up to 20 minutes. Especially the Anaconda3 install is very time consuming without any 
progress indication, please be patient.

By the end of the successful setup the script will inform you about the location of the CNTK Python 
environment batch file and of the location of CNTK Python examples. 

You can now **close the PowerShell window**. All other installation steps or your work with the Microsoft 
Cognitive Toolkit should be performed from a standard Windows command prompt.

**Step 4 Update your GPU Driver**

If you have an NVidia graphics card on your system, the card can be used to accelerate the operation
of the Microsoft Cognitive Toolkit. Please ensure that you have the [latest NVIDIA driver](http://www.nvidia.com/drivers) 
installed. In addition utilization of an NVidia graphics card requires a binary Cognitive Toolkit 
package supporting GPU or GPU with 1bit-SGD. 

**Step 5 Verify the setup from Python**

During this step we describe the basic steps to verify a succesful installation by using the Cognitive 
Toolkit Python API.

First you need to **activate** the CNTK environment by opening a standard Windows command prompt 
(not a Powershell prompt) and running the batch file created by the installation script (see Step 3).

> Note: you will need to do this every time you plan to run CNTK.

In our example it will be:
```
c:\local\cntk\scripts\cntkpy34.bat
```

This script will also add your CNTK installation to your current PATH environment

 - Run the examples
 
   Change into the Python example directory inside the cloned CNTK github repository and run 
   the FeedForward example:
  ```
  cd c:\repos\CNTK\bindings\python\examples
  python NumpyInterop/FeedForwardNet.py
  ```
  You will see the following output on the console:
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

 - Run the tutorials
 
  The Toolkit contains several tutorials based on Jupyter notebooks. To use them, execute the following commands:
  ```
  cd c:\repos\CNTK\bindings\python\tutorials
  jupyter notebook
  ```
  This will start a browser with the available notebooks. 
  
**Step 6 Verify the setup (BrainScript)**

Perform the following command in the CNTK environment command prompt (see previous step):

```
cd c:\repos\CNTK\Examples\Other\Simple2d\Data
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

---------------
 
### Installation steps for Linux

Please follow the steps below to install the binaries. The installation script will additionally download the necessary dependencies and clone the CNTK repository, so an Internet connection is required when running the script.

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