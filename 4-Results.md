# Median threshold bitmap alignment

We align two images of different exposures from the lamp dataset. First download the lamp dataset into a lamp/ subdirectory.

    >> clear all; folder = 'lamp'; align_2_lamps;

<a href="https://raw.githubusercontent.com/wiki/boonjiashen/HDR/images/results/MTB_lamp.jpg">[[images/results/MTB_lamp.jpg]]</a>

# HDR images from Zhang

Here we show the HDR image obtained by running MATLAB's HDR algorithms (top) and our implementations (bottom) on the Zhang dataset. First unzip the Zhang dataset into a zhang/ subdirectory.

    >> cd baseline
    >> clear all; folder = '../zhang'; baseline;
    >> cd ../Implementation_1
    >> clear all; folder = '../zhang'; HDR;

[[images/results/baseline_zhang.jpg|width=500px|align=left]]  
*Above: MATLAB's implementation*

[[images/results/reinhard_zhang.jpg|width=500px|align=left]]  
*Above: Our implementation of Reinhard02*

[[images/results/bilateral_zhang.jpg|width=500px|align=left]]  
*Above: Our implementation of Durand02*


# HDR images from minion dataset

Here we show the HDR images obtained by running MATLAB's HDR algorithms (top) and our implementations (bottom) on the minion dataset. First unzip the minion dataset into a minion/ subdirectory.

    >> cd baseline
    >> clear all; folder = '../minion'; baseline;
    >> cd ../Implementation_1
    >> clear all; folder = '../minion'; HDR;

[[images/results/baseline_minion.jpg|width=500px|align=left]]  
*Above: MATLAB's implementation*

[[images/results/reinhard_minion.jpg|width=500px|align=left]]  
*Above: Our implementation of Reinhard02*

[[images/results/bilateral_minion.jpg|width=500px|align=left]]  
*Above: Our implementation of Durand02*