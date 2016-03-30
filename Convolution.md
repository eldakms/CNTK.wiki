Compute the convolution of a weight matrix with an image. There is a simplified syntax for 2D convolutions and more advanced syntax for ND convolutions.
2D convolution syntax is:
```
Convolution(w, image, kernelWidth, kernelHeight, horizontalStride, verticalStride, [zeroPadding=false, maxTempMemSizeInSamples=0, imageLayout="HWC"|cudnn"])
```
Where:
* `w` - convolution weight matrix, it has the dimensions of `[outputChannels, kernelWidth * kernelHeight * inputChannels]`.
* `image` - the input image.
* `kernelWidth` - width of the kernel
* `kernelHeight` - height of the kernel
* `horizontalStride` - stride in horizontal direction
* `verticalStride` - stride in vertical direction
* `zeroPadding` - [named optional] specifies whether the sides of the image should be padded with zeros. Default is false.
* `maxTempMemSizeInSamples` - [named optional] maximum amount of auxiliary memory (in samples) that should be reserved to perform convolution operations. Some convolution engines (e.g. cuDNN and GEMM-based engines) can benefit from using workspace as it may improve performance. However, sometimes this may lead to higher memory utilization. Default is 0 which means the same as the input samples.
* `imageLayout` - [named optional] the storage format of each image. By default it’s `HWC`, which means each image is stored as `[channel, width, height]` in column major. If you use cuDNN to speed up training, you should
set it to `cudnn`, which means each image is stored as `[width, height, channel]`. Note that `cudnn` layout will work both on GPU and CPU so it is recommended to use it by default.
