# Software

## Facial Recognition

For facial recognition, I will use a pre-trained model of my face due to the difficulties with a self-training model.

- I have decided to use TensorFlow as the core framework for building my facial recognition network
- I have started it off by following TensorFlows tutorial on making a neural network with nminst preset fashion dataset.
The next step will be making my own preprocessed data set of my face.

## Collision Avoidance

For Collision Avoidance I am looking at 2 different methods 

### DepthMaps
DepthMapping allows me to take any image and workout what is close and what is further away this will allow for a more consistent and flexible collision avoidance system although it will be more advanced and take more time to figureout.

### Object Detection
Object detection is easy with a pre-trained model but is limited by what it is trained by meaning in unknown scenarios it could cause issues that may lead to failure.


### Both

I have the option of running both but this may lead to significant performance issues especially with the given hardware I am using.

## Control Software