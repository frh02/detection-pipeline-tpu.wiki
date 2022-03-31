Welcome to the detection-pipeline-tpu wiki!

This page gives a detailed layout on how to generate a custom object detection on Google Coral TPU. The first step is to curate the dataset for model training. The model we have used for the object detection task is EfficientDet lite model which is the state of art model for object detection on edge devices. The code for model trainig is provided in `src\train.py`. But before we start the model training we will curate the data in the following format: 


### Structure of the Dataset:
```
├──  dataset  
    └── train
        └──images
        └──annotations  
    └── validation
        └──images
        └──annotations   
    └── test
        └──images
        └──annotations

```
The annotations consist of bounding box co-ordinates of the objects in .xml format which is saved in *dataset/train/annotations*

Labels of the images for training are saved in **face_labels.txt** and can have multiple labels. 

We need the annotations for the bounding box in `xml` format as the efficientdet model uses the PASCAL VOC format for annotations. 

We used an open source API [Roboflow](https://roboflow.com/) for custom image labelling and generating annotations. A turorial to do the same is given in the link [here](https://docs.roboflow.com/annotate#:~:text=The%20self%2Dservice%20version%20of,the%20rest%20of%20your%20team.) 


### Training the model for Object Detection:

Once we have the labelled dataset with proper annotations we can go to the next step of model training. There are different versions of the EfficientDet Lite model based on the model latency and model size, for more information about the model please visit this [link](https://coral.ai/models/object-detection/). In this project we have several pretrained models for face detection for Coral Edge Tpu. 

The model trainig script can be found here [train.py](src/train.py)
