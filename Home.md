# Introduction
This project is an exploration of several techniques in high dynamic range imaging (HDR). This documentation details the techniques that we have explored, how to run our code, results, as well as the datasets that we have created and tested on.

# Functionality
* Estimation of camera response function and forming a radiance map
* Reinhard Tone Mapping
* Median threshold bitmap alignment
* Bilateral filter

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

# Citations
* **Paul E. Debevec, Jitendra Malik, [Recovering High Dynamic Range Radiance Maps from Photographs] (http://vsingh-www.cs.wisc.edu/cs766-12/lec/debevec-siggraph97.pdf)**, SIGGRAPH 1997.
* **Erik Reinhard, Michael Stark, Peter Shirley, Jim Ferwerda, [Photographics Tone Reproduction for Digital Images] (http://pages.cs.wisc.edu/~lizhang/courses/cs766-2012f/projects/hdr/Reinhard2002PTR.pdf)**, SIGGRAPH 2002.
* **Fredo Durand, Julie Dorsey, [Fast Bilateral Filtering for the Display of High Dynamic Range Images](http://pages.cs.wisc.edu/~lizhang/courses/cs766-2012f/projects/hdr/DurandBilateral.pdf)**, SIGGRAPH 2002.
* **Greg Ward, [Fast, Robust Image Registration for Compositing High Dynamic Range Photographs from Handheld Exposures] (http://citeseerx.ist.psu.edu/viewdoc/summary?doi=10.1.1.59.277)**, JOURNAL OF GRAPHICS TOOLS 2003.