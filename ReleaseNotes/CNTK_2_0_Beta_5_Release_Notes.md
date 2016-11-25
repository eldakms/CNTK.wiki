## CNTK v.2.0 Beta 5 Release Notes

This is a summary of new features delivered with the Beta 5 release of CNTK V.2.0.

### Windows: The Microsoft Cognitive Toolkit and NVIDIA Cuda 8

With this Beta release we moved the Windows version of the Cognitive Toolkit to support NVIDIA Cuda 8. The binary beta 5 packages are already build with CUDA 8. If you are a developer and are building CNTK on your own system you can still continue using CUDA7.5 in this beta. This will change soon, please read details on [this page](./CNTK-move-to-Cuda8.md)

### Linux: The Microsoft Cognitive Toolkit and NVIDIA Cuda 8

In this Beta the Microsoft Cognitive Toolkit is only supporting NVIDIA Cuda 7.5 on Linux. We expect to move the Linux version of the toolkit to Cuda 8 shortly.

### Support for training on one-hot and sparse arrays via NumPy
 
Until now, sparse support was only provided when using the high-speed readers. With this version, one can also provide data via one-hot vectors and CSR matrices.
 
One-hot vectors can be provided by calling one_hot(batch) on the minibatch of index data.
For sparse arrays, scipy.sparse’s csr_matrix is supported. Any other format supported by scipy (e.g. CSC, DOK, or LIL) can be converted to CSR format via their .tocsr() function.

### Nuget / Eval 

A new Nuget package with the latest eval DLL (managed and native) is [available](https://github.com/Microsoft/CNTK/wiki/NuGet-Package). The `EvaluateRgbImage` function in the [managed Eval API](https://github.com/Microsoft/CNTK/wiki/Managed-EvalDLL-API) improves speed of image evaluation. 

### Performance

In the CNTK Text Format deserializer the memory footprint is reduced significantly. This will improve performance and scalability. 

### Stability Improvements

We continue fine tuning features and fixing bugs - thank you once again for the constant feedback!

### Documentation and Tutorials 

We improve/update documentation continuously. We also are adding new tutorials as quickly as possible. If you have a tutorial you want to contribute, please let us know!

The lastest tutoria we added explains [Sequence-to-Sequence](https://github.com/Microsoft/CNTK/blob/v2.0.beta5.0/Tutorials/CNTK_204_Sequence_To_Sequence.ipynb)
