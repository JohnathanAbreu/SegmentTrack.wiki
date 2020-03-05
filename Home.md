Welcome to the SegmentTrack wiki!


It starts by pre-processing the frame. Enhanced Local Contrast (CLAHE) and median filter is used. 

![Picture1](https://user-images.githubusercontent.com/44913276/75934638-d104a980-5e5b-11ea-8561-b147d73b655e.png)

Next step is segmentation. Canny or Adaptive Threshold can be choosed. 
Here is the result after using Adaptive Threshold removing smaller blobs.

![Picture2](https://user-images.githubusercontent.com/44913276/75935178-4de45300-5e5d-11ea-8ce0-8458b574e101.png)

Then, the contour of each blob is extracted. Each contour will have a centroid (in red) and 3 descriptors. 
By comparing the descriptors, the algorithm will look for the same contour of the previous frame in the next frame by similary.
The first contour on the list that passes the 3 similarity criteria will be chosen as the new tracked contour. 

The descriptors are:

1. Distance from the candidate centroid to the previous tracked contour's centroid.
2. Mean distance of 10 equally spaced points in the contour to its centroid location.
3. Number of pixels in the contour.

Here is an image with the extracted contours, along with their indexes and 3 descriptors.

![Picture2 5](https://user-images.githubusercontent.com/44913276/75935729-e0d1bd00-5e5e-11ea-8767-a023deabf831.png)

Once the user selects which contour to track by placing the purple circle next to a centroid, the selected contour will be tracked and laid over the original frame, segmenting an area with high contrast.

![Picture3](https://user-images.githubusercontent.com/44913276/75935765-f2b36000-5e5e-11ea-9fd2-18b2a9019997.png)

![Picture4](https://user-images.githubusercontent.com/44913276/75936749-d238d500-5e61-11ea-925b-ac347e6ac32b.png)





