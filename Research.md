# Research

## Robot OS

The use of Robot OS (ROS) is incompatible with the standard raspberry pi OS so I have made the choice to swap to ubuntu server 24.04 this will allow me to use ROS it will also allow my pi to have extra processing power which will be crucial for the image detection software.

- Issues will not install turns out ros only supports up to ubuntu server 20.04.
The fix was using ros 2 which supports ubuntu server 22.04 and up

I am using the barebones version of ros 2
This choice was made over the full version for a couple of reasons the big one being all the 3D elements are not available to me anyway as I am running a headless operating system.
But also having the barebones version means I can remove much of the bloat and just add packages I need to allow it to run as quickly and efficiently as possible.

Fun Fact It took me 3 hours from Raspberry Pi Setup too getting Ros Installed and setup

## Computer Vision

### Collision Avoidance

For Collision Avoidance I am looking at 2 different methods 

#### DepthMaps
DepthMapping allows me to take any image and workout what is close and what is further away this will allow for a more consistent and flexible collision avoidance system although it will be more advanced and take more time to figureout.

#### Object Detection
Object detection is easy with a pre-trained model but is limited by what it is trained by meaning in unknown scenarios it could cause issues that may lead to failure.

### Both

I have the option of running both but this may lead to significant performance issues especially with the given hardware I am using.

### Facial Recognition
The initial idea I had was using tensorflow to train images of myself to practise this I was using nmist pre trained images which was too be swapped out with my face but after more research I came across dlib and face_recognition library which was built on dlib and allowed for an easier use with a reliable outcome.

```
import tensorflow as tf

import numpy as np
import matplotlib.pyplot as plt

fashion_mnist = tf.keras.datasets.fashion_mnist

(train_images, train_labels), (test_images, test_labels) = fashion_mnist.load_data()

class_names = ['T-shirt/top', 'Trouser', 'Pullover', 'Dress', 'Coat',
               'Sandal', 'Shirt', 'Sneaker', 'Bag', 'Ankle boot']

print(train_images.shape)

model = tf.keras.Sequential([
    tf.keras.layers.Flatten(input_shape=(28, 28)),
    tf.keras.layers.Dense(128, activation='relu'),
    tf.keras.layers.Dense(10)
])

model.compile(optimizer='adam',
              loss=tf.keras.losses.SparseCategoricalCrossentropy(from_logits=True),
              metrics=['accuracy'])

model.fit(train_images, train_labels, epochs=10)

test_loss, test_acc = model.evaluate(test_images,  test_labels, verbose=2)

print('\nTest accuracy:', test_acc)

probability_model = tf.keras.Sequential([model, 
                                         tf.keras.layers.Softmax()])

predictions = probability_model.predict(test_images)
```


The facial recognition can be set to multiple people or just one in this case we will then be able to use the returned result of a recognized person to tell the robot to go to them. You could also have it make particular noises when it see someone such as friendly or menacing noises depending on the person.

![image](https://github.com/fuzzyers/Droid/assets/104363831/698d47b2-4ce4-48b9-a0d3-ee3c3413e0da)
![image](https://github.com/fuzzyers/Droid/assets/104363831/9815cc98-679a-4014-8978-b964d3461619)
![image](https://github.com/fuzzyers/Droid/assets/104363831/78a9a7a2-16ac-4695-9dee-e0a8cf1f5f1e)

## Power
I have upgraded my servo motor to a bigger one that will able to handle the increased demands on it but with this change, we will be requiring greater yield in power
- SevoMotor will be running at 6-8 volts
- Arduino which is recommended to be run between 6-12 Volts
- Raspberry Pi which will be running at 5 volts
- Brushless motors for driving the legs x2

In terms of how I will achieve my power requirements, I could use a power tool battery such as a Ryobi 18 volt
the advantages here would allow me to use up to 18v as well as it will be easily removed and charged its a common product that I already have access to minimizing cost all I would need is a [Ryobi Battery Adapter](https://www.temu.com/ul/kuiper/un9.html?subj=goods-un&_bg_fs=1&_p_jump_id=894&_x_vst_scene=adg&goods_id=601099526745917&sku_id=17592261555283&adg_ctx=a-a30cd795~c-89ac14db~f-0745d69b&_x_ads_sub_channel=shopping&_p_rfs=1&_x_ns_prz_type=3&_x_ns_sku_id=17592261555283&mrk_rec=1&_x_ads_channel=google&_x_gmc_account=710697488&_x_login_type=Google&_x_ads_account=3835417315&_x_ads_set=19907127796&_x_ads_id=150356926729&_x_ads_creative_id=652772313520&_x_ns_source=g&_x_ns_gclid=CjwKCAjw57exBhAsEiwAaIxaZqRVkVbKY2eH5wYv4EMciMe4falwl0hRdtaiYxYXPWXJSZ9cjZ0QyhoCP3wQAvD_BwE&_x_ns_placement=&_x_ns_match_type=&_x_ns_ad_position=&_x_ns_product_id=17592261555283&_x_ns_target=&_x_ns_devicemodel=&_x_ns_wbraid=Cj8KCQjwxLKxBhDfARIuAM7nQVbAIf2rQErmJKsAJ1eSeSnHJuBojFuv0T6u_SBnwRyIKV0YXZFvtT0SWhoC6CE&_x_ns_gbraid=0AAAAAo4mICGbVmQqdPQcE088oAV2YiJi4&_x_ns_targetid=pla-2141531469527&gad_source=1&gclid=CjwKCAjw57exBhAsEiwAaIxaZqRVkVbKY2eH5wYv4EMciMe4falwl0hRdtaiYxYXPWXJSZ9cjZ0QyhoCP3wQAvD_BwE&is_back=1)

I have decided to go corded due to time constraints caused by issues with faulty parts pushing me back If I have time I will use a battery pack with double A's. The only issue with this is that it will die really quickly but it will be easy to work with and double A's are easy to aquire.

## Out of Scope.

### Navigation 
Lidar Slam maps could be used to build map of the area 

I could have taken a different path instead of trying to build my own complex computervision navigation system which was designed to run with a camera I could of used Robot OS as the primary middlewear which would allow for me to use premade nodes that have been designed and already worked out.
One of the methods they use in ROS for navigation is a process called SLAM which stands for Simultaneous Localization and Mapping this would be used to build a digital map of the environment.
Its made up of 2 main components Mapping which is the digital map of the environment I mentioned before and 
localization determining the robots position on said map.
It also uses path planning to for deciding where to move this obviously being quite a desirable way of doing the movement because you wouldn't have aimless and inconsistent navigation from the robot it would know where its going at all times.