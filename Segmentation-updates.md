created on 17/11/21

17/11/21, 14:48 
I uploaded a segmentation code (segmentation22.m) on the main channel. It's a quite simple code and written without OpticalFlow algorithm to detect lead droplets during solidification (PETRA21_009a). You can simply play with the code, especially, imreducehaze, imadjust, and other thresholding parameters.

17/11/21, 22:03
Updated segmentation22.m 
now the segmentation includes Otsu thresholding + optical flow. Particles which satisfy two algorithms are counted.