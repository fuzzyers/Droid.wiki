# Software

## Facial Recognition

For facial recognition, I will use a pre-trained model of my face due to the difficulties with a self-training model.

- I have decided to use TensorFlow as the core framework for building my facial recognition network
- I have started it off by following TensorFlows tutorial on making a neural network with nminst preset fashion dataset.
The next step will be making my own preprocessed data set of my face.

I have since pivoted in the final version of my Facial Recognition Software

When the person is seen it will enter pet mode.

When in pet mode it will move towards the person as long as they are in line of sight.
When the person leaves there line of sight they will do a 360 degree turn and check if they can find the person
if they cannot refind the person they will then return to just ambling around trying not to hit anything

## Control Software

The controller will interpret the data it receives from the computer vision scripts (facial recognition, depth mapping and object detection)
It also has I2C setup for interacting with arduino where it will send the commands for what to do based off of what has been determined by the computer vision scripts.