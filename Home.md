# Introduction
This project is an exploration of several techniques in high dynamic range imaging (HDR). This documentation details the techniques that we have explored, how to run our code, results, as well as the datasets that we have created and tested on.

# Functionality
* **[Debevec '97](http://vsingh-www.cs.wisc.edu/cs766-12/lec/debevec-siggraph97.pdf)** - estimation of camera response function and forming a radiance map
* **[Reinhard '02](http://pages.cs.wisc.edu/~lizhang/courses/cs766-2012f/projects/hdr/Reinhard2002PTR.pdf)** - tone mapping
* **[Ward '03](http://citeseerx.ist.psu.edu/viewdoc/summary?doi=10.1.1.59.277)** - median threshold bitmap alignment
* **[Durand '02](http://pages.cs.wisc.edu/~lizhang/courses/cs766-2012f/projects/hdr/DurandBilateral.pdf)** - Bilateral filter
* **[Paul E. Debevec and Jitendra Malik. 1997. Recovering high dynamic range radiance maps from photographs. In Proceedings of the 24th annual conference on Computer graphics and interactive techniques (SIGGRAPH '97)](http://vsingh-www.cs.wisc.edu/cs766-12/lec/debevec-siggraph97.pdf)**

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