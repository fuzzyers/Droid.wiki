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

## Depth Mapping

I have written an depth mapping script that will be used in determining if the robot is going to hit a wall or a person.
This would make the robot safer to the world around it as its less likely to be running into people. It allows it to be more dynamic than object detection which was the original idea as it doesn't have to know what each individual item is or be able to recognize there's something there to then avoid it as it is not limited to its training knowledge.
It is also more suited to varied environments due to its limitless capability it can be put inside or outside and work equally well.
Although there are disadvantages that exist with all the computer vision scripts I have and that's processing costs they all take a couple of seconds to return a result this means that the control software has to account for this and slow the robot down meaning it can only move as fast as the processing and will have to sit stationary a lot more or utilize other pieces of hardware.
It may also have varying results based on light level and other environmental effects.

## Facial Depth
I have since taken the facial recognition scrapped and put depth measuring inside the script this gives us the added advantage that now it is able to give an estimate of how far away the person is it is looking for the idea being that it won't try to move to close to the person and will stop moving when it sees that it is close to them.

## Control Software

The controller will interpret the data it receives from the computer vision scripts (facial recognition, depth mapping and object detection)
It also has I2C setup for interacting with arduino where it will send the commands for what to do based off of what has been determined by the computer vision scripts.