# Introduction
This project is an exploration of several techniques in high dynamic range imaging (HDR). This documentation details the techniques that we have explored, how to run our code, results, as well as the datasets that we have created and tested on.

# Functionality
All the features implemented
* Basic functionality (estimation of camera response function, Reinhart tone mapping, Debevec radiance map)
* MTB alignment
* Durand Bilateral filter

# Datasets

## Lamp series

The lamp series was the first set of images that we collected. The scene is of
a lamp illuminating a small ornament in a dark room. The camera was not mounted
on a tripod but instead set on a small box, and as such long exposure shots
could be taken but images are not well aligned.

We use this dataset to test our MTB alignment implementation.

Some of the images in the dataset are shown below.

[[lamp_shrunk/IMG_0711.jpeg|width=200px]]
[[lamp_shrunk/IMG_0714.jpeg|width=200px]]
[[lamp_shrunk/IMG_0717.jpeg|width=200px]]
[[lamp_shrunk/IMG_0718.jpeg|width=200px]]
[[lamp_shrunk/IMG_0720.jpeg|width=200px]]
[[lamp_shrunk/IMG_0721.jpeg|width=200px]]

# How to run code

Code snippets and expected results

# Results from Zhang dataset and our dataset

# Authors
* Jia-Shen Boon <boon@cs.wisc.edu>
* Urmish Thakker <uthakker@cs.wisc.edu>
