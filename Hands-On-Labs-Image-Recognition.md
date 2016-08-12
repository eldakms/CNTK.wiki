(This tutorial is under construction)

# Hands-On Lab: Image recognition with Convolutional Networks, Batch Normalization, and Residual Nets

This hands-on lab shows how to implement convolution-based image recognition with CNTK.
We will start with a common convolutional image-recognition architecture, add Batch Normalization,
and then extend it into a Residual Network (ResNet-18).

### Prerequisites

We assume that you have already installed CNTK and can run the CNTK command.
If not, please [see here](./CNTK-Binary-Download-and-Configuration) for setup instructions.

Next, please download this small ZIP archive with the files for this tutorial, expand them,
and set your working directory to the root (Tutorials/Image/CIFAR-10).

Lastly we must download and convert the CIFAR-10 data set. The conversion step will take about 10 minute. Please execute the following two Python scripts which you will find in the working directory:

    wget -rc http://www.cs.toronto.edu/~kriz/cifar-10-python.tar.gz
    tar xvf www.cs.toronto.edu/~kriz/cifar-10-python.tar.gz
    python CifarConverter.py cifar-10-batches-py

This converts the images into PNG files, 50000 for training and 10000 for testing, which will be placed into the follow two directories, respectively: `cifar-10-batches-py/data/train` and `cifar-10-batches-py/data/test`.

The files we reference in this tutorial are:

* ...

## Model Structure

We will start this tutorial with a simple convolutional model. It consists of 3 layers of 5x5 convolutions + non-linearity + 2x dimension reduction by 3x3 max-pooling, which are then followed by two dense hidden layers.
Or, as a CNTK network description:

    featNorm = features - Constant (128)
    l1 = ConvolutionalLayer {32, (5:5), pad = true, activation = ReLU,
                            init = "gaussian", initValueScale = 0.0043} (featNorm)
    p1 = MaxPoolingLayer {(3:3), stride = (2:2)} (l1)
    l2 = ConvolutionalLayer {32, (5:5), pad = true, activation = ReLU,
                             init = "gaussian", initValueScale = 1.414} (p1)
    p2 = MaxPoolingLayer {(3:3), stride = (2:2)} (l2)
    l3 = ConvolutionalLayer {64, (5:5), pad = true, activation = ReLU,
                             init = "gaussian", initValueScale = 1.414} (p2)
    p3 = MaxPoolingLayer {(3:3), stride = (2:2)} (l3)
    d1 = DenseLayer {64, activation = ReLU, init = "gaussian", initValueScale = 12} (p3)
    z  = LinearLayer {labelDim, init = "gaussian", initValueScale = 1.5} (d1)

## CNTK Configuration

To train and test this model 

### Complete Config File

### Running it
