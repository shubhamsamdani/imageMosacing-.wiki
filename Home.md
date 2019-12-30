Welcome to the image mosaicing- 

This project demonstrates how to perform image stitching(mosaicing) and panorama construction using Matlab, although the same steps can be performed in python too. 

Our panorama stitching algorithm consists of four steps:

Step #1: Detect keypoints (DoG, Harris, etc.) and extract local invariant descriptors like SIFT, SURF, etc. (these are selected manually) from the two input images.

Step #2: Matching the descriptors between the two images.

Step #3: Because correspondences will likely contain a lot of noise, we typically use RANSAC to robustly estimate the homography matrix using our matched feature vectors.

Step #4: Apply a warping transformation using the homography matrix obtained from Step #3.

***
Demenstoration: 
![Image 1](https://drive.google.com/open?id=1j6h7p4IFUneVgwINYRxt_N-_oWwNHXu9)                                      ![Image 2](https://drive.google.com/open?id=1pjztxqedbqhiHfm7NANHD7yIFrkf8qXa)

![Result](https://drive.google.com/open?id=1nOrzorAFOTsBxzqWKsriHCW5ozsry6UF)