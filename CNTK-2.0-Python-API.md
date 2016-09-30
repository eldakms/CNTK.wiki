The first cut of the CNTK v2 Python and C++ APIs are now available. These APIs enable programmatically defining CNTK models and drive their training/evaluation, using either built-in data readers or user supplied data in native Python numpy/C++ arrays. 

[Note: This is an alpha release meant for early users to try the bits and provide feedback on the usability and functional aspects of the API. Currently there are a few known limitations and rough edges (listed at the bottom of this page) that are being addressed. ]
 
# Installation:
## Pip Package:

[Note: If you previously installed an earlier version of the CNTK 2.0 python pip package, you can simply update your installation by running this command from your Python 3.5 (on Linux) and Python 3.4 (on Windows) environment and : 

Windows (CPU only):    **pip install --upgrade [Windows pip package path]**]

Windows (GPU and CPU): **pip install --upgrade [Windows pip package path]**]

Linux   (CPU only):    **pip install --upgrade [Windows pip package path]**]

Linux   (GPU and CPU): **pip install --upgrade [Windows pip package path]**]



1. Follow the instructions on the CNTK github wiki page [CNTK Binary Download and Configuration](https://github.com/Microsoft/CNTK/wiki/CNTK-Binary-Download-and-Configuration) to install the necessary prerequisites for running CNTK binary installation on your machine. 
   
   [Note: Please only follow the prerequisites section – download of the binaries is not required since they are part of the pip package you will install in the next step.]

2. On Linux install [Anaconda python 3.5](https://repo.continuum.io/archive/Anaconda3-4.2.0-Linux-x86_64.sh)

   On Windows, currently the bindings only work with Python 3.4 so either install [Anaconda Python 3.4](https://repo.continuum.io/archive/Anaconda3-2.3.0-Windows-x86_64.exe) or create a Python 3.4.3 environment in your existing Python 3.5 anaconda or miniconda installation using the following commands:

      **conda create --name cntk python=3.4.3 numpy scipy**

      **activate cntk**

   [Note: Make sure that the python version installed above is what you use for the remainder of the instructions.]

4. Upgrade pip: **python -m pip install --upgrade pip**

   [Note: If you get an error about insufficient permissions, run the command from an elevated command prompt]

5. Install CNTK Pip package: 

   Windows (CPU only):    **pip install --upgrade [Windows pip package path]**]

   Windows (GPU and CPU): **pip install --upgrade [Windows pip package path]**]

   Linux   (CPU only):    **pip install --upgrade [Windows pip package path]**]

   Linux   (GPU and CPU): **pip install --upgrade [Windows pip package path]**]


6. Get a clone (or update your existing clone) of the CNTK repository (master branch) to get the python examples and training data files used in these examples.

7. Include the examples directory in PYTHONPATH:

   Windows: **setx PYTHONPATH [CNTK repo root]\bindings\python\examples;%PYTHONPATH%**

   Linux:   **export PYTHONPATH=[CNTK repo root]/bindings/python/examples:$PYTHONPATH** 

8. Verify PYTHONPATH is appropriately updated (on Windows this will require launching a new command window) and run an example from inside the [CNTK clone root]/bindings/python directory to verify your installation:

   **python examples/NumpyInterop/feedforwardNet.py**



## From CNTK sources (latest and greatest live code): 
1. If you do not have CNTK development environment already setup on your machine, follow the instructions on CNTK github wiki to do so.

   [Setting up CNTK on Windows](https://github.com/Microsoft/CNTK/wiki/Setup-CNTK-on-Windows)

   [Setting up CNTK on Linux](https://github.com/Microsoft/CNTK/wiki/Setup-CNTK-on-Linux)

2. Do a build of CNTK (Release flavor).

3. Download and install [SWIG 3.0.10](http://www.swig.org/download.html)

2. On Linux install [Anaconda python 3.5](https://repo.continuum.io/archive/Anaconda3-4.2.0-Linux-x86_64.sh)

   On Windows, currently the bindings only work with Python 3.4 so either install [Anaconda Python 3.4](https://repo.continuum.io/archive/Anaconda3-2.3.0-Windows-x86_64.exe) or create a Python 3.4.3 environment in your existing Python 3.5 anaconda or miniconda installation using the following commands:

      **conda create --name cntk python=3.4.3 numpy scipy**

      **activate cntk**

   [Note: Make sure that the python version installed above is what you use for the remainder of the instructions.]

5. Follow the instructions in [CNTK clone root]/bindings/python/readme.txt file to build the python bindings. You should properly set the PYTHON_LIB and SWIG variables in the “bindings/python/cntk/swig/swig.bat” file to the corresponding installation locations on your machine for a successful build of the python bindings.

6. Follow the instructions in “section # a” of [CNTK clone root]/bindings/python/readme.txt to setup PATH and PYTHONPATH appropriately and then run the examples from inside the [CNTK clone root]/bindings/python directory, to verify your installation:

   **python examples/NumpyInterop/feedforwardNet.py**

# Documentation:
The API documentation is currently in progress and detailed operator and tutorials will become available very soon. Currently the main form of documentation are Docstrings which are available for most of the python APIs that are displayed by intellisense. Also the core C++ APIs [CNTKLibrary.h](https://github.com/Microsoft/CNTK/blob/master/Source/CNTKv2LibraryDll/API/CNTKLibrary.h) have fairly detailed documentation for the entire API, in case you want to lookup something that doesn't yet have a python docstring documentation though SWIG generated python wrapper is available for use.
 
# Examples:
The best way to learn about the APIs currently, is to look at the following examples in the [CNTK clone root]/bindings/python/examples directory:

- [MNIST](https://github.com/Microsoft/CNTK/blob/master/bindings/python/examples/MNIST/SimpleMNIST.py): A fully connected feed-forward model for classification of MNIST images. (follow the instructions in Examples/Image/MNIST/README.md)

- [CifarRest](https://github.com/Microsoft/CNTK/blob/master/bindings/python/examples/CifarResNet/CifarResNet.py): An image classification ResNet model for training on the CIFAR image dataset. (follow the instructions in Examples/Image/Miscellaneous/CIFAR-10/README.md to get the CIFAR dataset and convert it to the CNTK supported format)

- [SequenceClassification](https://github.com/Microsoft/CNTK/blob/master/bindings/python/examples/SequenceClassification/SequenceClassification.py): An LSTM sequence classification model for text data.

- [Sequence2Sequence](https://github.com/Microsoft/CNTK/blob/master/bindings/python/examples/Sequence2Sequence/Sequence2Sequence.py): A sequence to sequence grapheme to phoneme translation model that trains on the CMUDict corpus.

- [NumpyInterop](https://github.com/Microsoft/CNTK/blob/master/bindings/python/examples/NumpyInterop/FeedForwardNet.py) – numpy interop example showing how to train a simple feed-forward network with training data fed using numpy arrays.


# Known issues and limitations:
This is an alpha release meant for early users to try the bits and provide feedback on the usability and functional aspects of the API. These bits have undergone limited testing so far, so expect some rough edges. Also, currently only a subset of the planned functionality is available; features like distributed training, automatic LR and MB size search and API extensibility will become available over the next few weeks. **Finally please expect the API to undergo further changes over the coming weeks, which may break backwards compatibility of programs written against the alpha release**.

## Known bugs:

- A known memory leak related message appears upon the first use of the API:

  **swig/python detected a memory leak of type 'std::vector< CNTK::Parameter,std::allocator< CNTK::Parameter > > *', no destructor found.**
  
- The core API itself is implemented in C++ for speed and efficiency and python bindings are created through SWIG. We are increasingly creating thin python wrappers for the APIs to attach docstrings to, but this is a work in progress and for some of the APIs, you may directly encounter SWIG generated API definitions (which are not the prettiest to read)

- Shape and dimension inference support is currently unavailable and the shapes of all Variable objects have to be fully specified.

- There is a known issue with the current model saving functionality due to which the names of Functions and Variables are not retained across save and load.