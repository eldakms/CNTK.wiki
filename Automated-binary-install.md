## Binary installation with scripts
Please follow the links for:

- [Windows](#installation-steps-for-windows)

- [Linux](#installation-steps-for-linux)

Note: The script installs a CNTK Python 3.4 environment with Anaconda 4.1.1 located at `C:\local\Anaconda3-4.1.1-Windows-x86_64\envs\cntk-py34` (Windows) or `~/anaconda3/envs/cntk-py34/` (Linux) with all packages required for CNTK v2 Python and notebooks.

#### Installation steps for Windows

Please follow the steps below to install the binaries. The installation script will additionally download the necessary dependencies and clone the CNTK repository, so an Internet connection is required when running the script.

**Step 1**: Download the appropriate binary package from [CNTK Releases page](https://github.com/Microsoft/CNTK/releases).
Windows might try to block script execution from a downloaded package from the Internet.
Right-click on the downloaded .zip file, choose Properties, and, if near the bottom it says "This file came from another computer and might be blocked to help protect this computer",, click the checkobx "Unblock" and and "OK".
Only then unpack the zip file into a local folder.

**Step 2**: Prepare to run PowerShell scripts:

- Open PowerShell with administrator privileges
- Click on Windows Start
- Search for Windows [PowerShell](https://cntk.ai/jup/v2doc/pswin-noadmin.png) (see below), Right click on the icon and select *Run as administrator*

<p style="text-align:center"><img src="https://cntk.ai/jup/v2doc/ps-with-admin.png", width=150></p>

- Type and run: `set-executionpolicy -executionpolicy unrestricted`. Upon being prompted, *select A*

<p style="text-align:center"><img src="https://cntk.ai/jup/v2doc/pswin-with-admin.png", width=600></p>

- Close the PowerShell window
- Start a new Windows PowerShell application similar to previous step (not in Administrator mode)

<p style="text-align:center"><img src="https://cntk.ai/jup/v2doc/pswin-noadmin.png", width=400></p>

**Step 3**: Run the PowerShell Installation script

Below we assume that you have unzipped the CNTK Binary package to `c:\local\`. 

- Run:
```
cd c:\local\cntk\Scripts\windows
.\install.ps1
```
The script will tell you what changes it is about to do on your machine and will emulate the installation steps. **No actual changes will be done to your machine at this point.**

If you are satisfied with the proposed changes, proceed to the actual installation. We recommend closing all running programs to avoid conflicts with the different installation procedures to be executed. **Start the installation** by running:
```
.\install.ps1 -execute
```
**IMPORTANT!** Expect *multiple* prompts from UAC (User Account Control) asking your agreement to run certain installation programs. 

Because the script needs to download some installation packages from remote locations expect, that running it will take some time (expect at least 20 minutes if none of the required pre-requisites are detected on your system).

By the end of the successful setup the script will inform you about the location of the CNTK Python environment batch file and of the location of CNTK Python examples. 

- Close the PowerShell window.

- For **GPU Systems**: Please ensure that you have the [latest NVIDIA driver](http://www.nvidia.com/drivers)

**Step 4**: Verify the setup (Python)

- **Activate CNTK environment** by opening Windows command prompt and activate the CNTK Python environment by executing the batch file specified by the installation script (see previous step). In our example it will be:
```
c:\local\cntk\scripts\cntkpy34.bat
```

> Please note, if you run the batch file CNTKPY34.BAT, it will add CNTK at the end of your current path. If you have previous versions of CNTK installed on your machine, you might want to remove them from the path environment.

- **Run the examples** from inside the `[CNTK clone root]\bindings\python\examples` directory, to verify your installation. Run `python NumpyInterop/FeedForwardNet.py`. You should see the following output on the console:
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
cd c:\repos\CNTK\bindings\python\tutorials
jupyter notebook
```

> This should spawn a browser with the available notebooks. Should your notebooks fail to execute, run `conda install jupyter` from the activated CNTK environment `cntk-py34`.

**Step 5 (Optional)**: Verify the setup (BrainScript)

Perform the following command in the CNTK Python environment command prompt (see previous step):

```
cd c:\repos\CNTK\Examples\Other\Simple2d\Data
```

* Testing with CPU: Run the following command
```
cntk configFile=../Config/Simple.cntk makeMode=false 1> out.txt 2>&1
```
Look for the string ```Builder Using```  in the resulting file ```out.txt```.  You should be able to find this line:
```
SimpleNetworkBuilder Using CPU
```

* Testing with GPU: Run the following command
```
cntk configFile=../Config/Simple.cntk deviceId=auto makeMode=false 1> out.txt 2>&1
```
Look for the string ```Builder Using```  in the resulting file ```out.txt```.  You should be able to find a line like this:
```
SimpleNetworkBuilder Using GPU 0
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
> This should spawn a browser with all available notebooks ready to be run. Should the notebooks fail to execute, additionally run `conda install jupyter` from the activated CNTK environment `cntk-py34`.

**Step 4 (Optional)**: Verify the setup (BrainScript)

Perform the following command in the CNTK Python environment (see previous step):
```
cd /home/username/cntk/Examples/Other/Simple2d/Data/
```

* Testing with CPU: Run the following commands
```
cntk configFile=../Config/Simple.cntk makeMode=false &> out
cat out | grep Builder
```
You should get the following output:
```
    SimpleNetworkBuilder = [
SimpleNetworkBuilder Using CPU
```

* Testing with GPU: Run the following command
```
cntk configFile=../Config/Simple.cntk deviceId=auto makeMode=false &> out
cat out | grep Builder
```
Look for the string ```Builder Using```  in the resulting file ```out.txt```.  You should get an output like this:
```
    SimpleNetworkBuilder = [
SimpleNetworkBuilder Using GPU 0
```
