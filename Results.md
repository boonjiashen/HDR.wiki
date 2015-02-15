# Median threshold bitmap alignment

We align two images of different exposures from the lamp dataset.

    >> clear all; folder = 'lamp'; extension = 'JPG'; align_2_lamps;

<a href="https://raw.githubusercontent.com/wiki/boonjiashen/HDR/images/results/MTB_lamp.jpg">[[images/results/MTB_lamp.jpg]]</a>

# Results from Zhang dataset and our dataset

Here we show the HDR image obtained by running MATLAB's HDR algorithms (top) and our implementations (bottom) on the Zhang dataset. First unzip the [Zhang](http://pages.cs.wisc.edu/~jiaxu/misc/exposures.zip) dataset into a zhang/ subdirectory.

    >> clear all; folder = 'zhang'; extension = 'jpg'; baseline;
    >> cd Implementation_1
    >> clear all; folder = '../zhang'; extensions = 'jpg'; HDR;

[[images/results/baseline_zhang.jpg]]
[[images/results/ours_zhang.jpg]]