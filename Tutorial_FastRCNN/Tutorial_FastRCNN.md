**Table of Contents**

- [Summary](#summary)
- [Setup](#setup)
- [Run the toy example](#run-the-toy-example)
- [Run Pascal VOC](#run-pascal-voc)
- [Train CNTK Fast R-CNN on your own data](#Train-CNTK-Fast-R-CNN-on-your-own-data)
- [Technical details](#technical-details)
- [Algorithm details](#algorithm-details)

# Summary

`Fast R-CNN` is an object detection algorithm proposed by `Ross Girshick` in 2015. 
The paper is accepted to ICCV 2015, and archived at https://arxiv.org/abs/1504.08083. 
Fast R-CNN builds on previous work to efficiently classify object proposals using deep convolutional networks. 
Compared to previous work, Fast R-CNN employs a `region of interest pooling` scheme that allows training to be single stage.

The following are the main resources for CNTK Fast R-CNN:

|:-----------------|:---
|Recipe            |[Brain Script config file](https://github.com/Microsoft/CNTK/blob/master/Examples/Image/Detection/FastRCNN/fastrcnn.cntk).
|Pretrained models |Download pretrained Fast R-CNN models for the [grocery](https://www.cntk.ai/Models/FRCN_Grocery/Fast-RCNN.model) data or the [Pascal VOC](https://www.cntk.ai/Models/FRCN_Pascal/Fast-RCNN.model) data set. 
|Data              |[Example data](#example-data-and-baseline-model) (food items in a fridge) and [Pascal VOC data](#run-pascal-voc).
|How to run        |Follow the description below.

# Setup

Currently, CNTK only supports `Python 3.4`. We recommend to install anaconda python [http://continuum.io/downloads](http://continuum.io/downloads) and create a python 3.4 environment using
```
conda create --name cntk python=3.4.3 numpy scipy
activate cntk
``` 

To run the code in this example, you need to install a few additional packages. Under Python 3.4 (64bit version assumed), go to the FastRCNN folder and run:

`pip install -r requirements.txt`

You will further need Scikit-Image and OpenCV to run these examples (and possibly numpy and scipy if your Python 3.4 package does not come with them). 
You need to download the corresponding wheel packages and install them manually. For Windows users, visit http://www.lfd.uci.edu/~gohlke/pythonlibs/, and download:

    scikit_image-0.12.3-cp34-cp34m-win_amd64.whl  
    opencv_python-3.1.0-cp34-cp34m-win_amd64.whl

Once you download the respective wheel binaries, install them with:

`pip install your_download_folder/scikit_image-0.12.3-cp34-cp34m-win_amd64.whl`  
`pip install your_download_folder/opencv_python-3.1.0-cp34-cp34m-win_amd64.whl`

This tutorial code assumes you are using 64bit version of Python 3.4, as the Fast R-CNN DLL files under [utils_win64](https://github.com/Microsoft/CNTK/tree/master/Examples/Image/Detection/FastRCNN/fastRCNN/utils3_win64) 
are prebuilt for this version. If your task requires the use of a different Python version, please recompile these DLL files yourself in the correct environment. 

The tutarial further assumes that the folder where cntk.exe resides is in your PATH environment variable.

## Example data and baseline model

We use a pretrained AlexNet model as the basis for Fast-R-CNN training. 
Both the example dataset and the pre-trained AlexNet model can be downloaded by running the following Python command from the FastRCNN folder:

`python install_fastrcnn.py`

# Run the toy example

All required scripts are in `<cntkroot>/Examples/Image/Detection/FastRCNN`.

## Quick guide

To run the toy example, make sure that the `datasetName` is set to `"grocery"` in `PARAMETERS.py`

* Run `A1_GenerateInputROIs.py` to generate the input ROIs for training and testing.
* Run `A2_RunCntk.py` to train a Fast R-CNN model and compute test results.
  * Alternatively you can download the pretrained CNTK Fast R-CNN model for the grocery example [here](https://www.cntk.ai/Models/FRCN_Grocery/Fast-RCNN.model). ([Details](#using-a-pretrained-model))
* Run `A3_ParseAndEvaluateOutput.py` to compute the mAP ([mean average precision](#map)) of the trained model.

The ouput from script A3 should contain the following:

```
Evaluating detections
AP for         avocado = 1.0000
AP for          orange = 0.2500
AP for          butter = 1.0000
AP for       champagne = 1.0000
AP for          eggBox = 0.7500
AP for          gerkin = 1.0000
AP for         joghurt = 1.0000
AP for         ketchup = 1.0000
AP for     orangeJuice = 1.0000
AP for           onion = 1.0000
AP for          pepper = 0.7600
AP for          tomato = 0.6400
AP for           water = 0.5000
AP for            milk = 1.0000
AP for         tabasco = 1.0000
AP for         mustard = 1.0000
Mean AP = 0.8688
DONE.
```

To visualize the bounding boxes and predicted labels you can run `B3_VisualizeOutputROIs.py`:

<p align="center">
<img src="nn_0WIN_20160803_11_28_42_Pro.jpg" alt="alt text" height="300"/>
<img src="nn_1WIN_20160803_11_42_36_Pro.jpg" alt="alt text" height="300"/>
<img src="nn_2WIN_20160803_11_46_03_Pro.jpg" alt="alt text" height="300"/>
<img src="nn_3WIN_20160803_11_48_26_Pro.jpg" alt="alt text" height="300"/>
<img src="nn_4WIN_20160803_12_37_07_Pro.jpg" alt="alt text" height="300"/>
</p>

## Step details

A1: Creates folders proc, cntkFiles, calls selective search and grid, writes cntk text format, parameterize in PARAMETERS.py, e.g. numROIs

A2: runs cntk using cntk.exe and a brain script config file ([details](#cntk-configuration)). The trained model is stored in cntkFiles/Output. 
During testing for each image and each corresponding ROI a label is predicted and stored in the files test.z and train.z.

A3: The evaluation step parses the CNTK output and computes the mAP comparing the predicted results with the ground truth annoations. [Non maximum suppression](#nms) is used to merge overlapping ROIs. 

### Using a pretrained model

Store model in the cntkFiles/Output folder under the corresponding proc sub-folder and rename to `Fast-RCNN` (remove `.model` file ending).

## Additional scripts

There are three optional scripts you can run to visualize and analyze the data:

* `B1_VisualizeInputROIs.py` visualizes the candidate input ROIs.
* `B2_EvaluateInputROIs.py` computes the recall of the ground truth ROIs with respect to the candidate ROIs.
* `B3_VisualizeOutputROIs.py` visualize the bounding boxes and predicted labels.

# Run Pascal VOC

Get the data, run A2 or use pretrained, run A3

# Train CNTK Fast R-CNN on your own data

Folder structure
Annotation scripts
Parameters

# Technical details

## Scripts and Parameters

## CNTK configuration

# Algorithm details

## Fast R-CNN
## Selective Search
## IoU
## NMS
## mAP



