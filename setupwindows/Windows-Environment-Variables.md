If you are building the Microsoft Cognitive Toolkit on your own machine, it requires several external components to be installed, as well as the definition of environment variables to facilitate the compile. Through the environment variable the CNTK build process can be adopted to the locations on your machine.

### Setting all required environment variables in batch mode
Almost all installation procedures described below involve some manual environment variables setting. In case you accept the default/suggested paths for the required prerequisite components, you may set all required environment variables by creating a batch file with the code below and run it (you need to do this as an administrator). The set of the variables implies that you install all mandatory and optional components for GPU enabled configuration.
```
setx  BOOST_INCLUDE_PATH c:\local\boost_1_60_0-msvc-14.0
setx  BOOST_LIB_PATH c:\local\boost_1_60_0-msvc-14.0\lib64-msvc-14.0
setx  CNTK_MKL_PATH c:\local\CNTKCustomMKL
setx  CUB_PATH c:\local\cub-1.4.1
setx  CUDNN_PATH C:\local\cudnn-8.0-v5.1\cuda
setx  OPENCV_PATH_V31 c:\local\Opencv3.1.0\build
setx  PROTOBUF_PATH c:\local\protobuf-3.1.0-vs15
setx  SWIG_PATH c:\local\swigwin-3.0.10
setx  ZLIB_PATH c:\local\zlib-vs15
```
Depending on your configuration, you may also need this: 
```
setx CNTK_ENABLE_1BitSGD true
```
Visual Studio needs to be closed and reopened to pick up any changes in environment variables!

After completing the installation steps below, you may verify that the required `PATH` environment variables were set by running the following set of commands:
```
dir "%BOOST_INCLUDE_PATH%"
dir "%BOOST_LIB_PATH%"
dir "%CNTK_MKL_PATH%"
dir "%CUB_PATH%"
dir "%CUDA_PATH%"
dir "%CUDA_PATH_V8_0%"
dir "%CUDNN_PATH%"
dir "%OPENCV_PATH_V31%"
dir "%PROTOBUF_PATH%"
dir "%SWIG_PATH%"
dir "%ZLIB_PATH%"
```
You may also run the commands above at the end of the component installation to ensure all paths contain the required files.
