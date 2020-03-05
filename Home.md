Welcome to the SegmentTrack wiki!


It starts by pre-processing the frame. Enhanced Local Contrast (CLAHE) and median filter is used. 

![Picture1](https://user-images.githubusercontent.com/44913276/75934638-d104a980-5e5b-11ea-8561-b147d73b655e.png)

Next step is segmentation. Canny or Adaptive Threshold can be choosed. 
Here is the result after using Adaptive Threshold removing smaller blobs.

![Picture2](https://user-images.githubusercontent.com/44913276/75935178-4de45300-5e5d-11ea-8ce0-8458b574e101.png)

Then, the contour of each blob is extracted. Each contour will have a centroid (in red) and 3 descriptors. 
By descriptor-matching, the algorithm will compare the tracked contour from the previous frame with the following one. 
The first contour on the list that passes the 3 similarity criteria will be chosen as the new tracked contour. 

This is how it looks like.

![Picture2 5](https://user-images.githubusercontent.com/44913276/75935729-e0d1bd00-5e5e-11ea-8767-a023deabf831.png)






