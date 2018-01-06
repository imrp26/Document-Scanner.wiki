# Welcome to the Document-Scanner wiki!

This is a simple document scanner made by me to implement some of the concepts of Computer Vision. The code contains a pretty heavy use of the OpenCV libraries. So, if the code is to be understood thoroughly, then its recommended to head over to the official documentation of OpenCV :- `https://opencv-python-tutroals.readthedocs.io/en/latest/` (assuming here that you are fairly comfy with using Python). 

That said, let's jump onto some of the concepts used here:

**1. Detection of Edges**

**2. Finding the Contours**

**3. Applying the Perspective Transform**

**Detection of Edges :**

The original image is resized, converted to _grayscale_ from **RGB**, then _Gaussian blurring_ is applied to remove high frequency noise and then finally Canny edge detection technique is applied. The original and the edge detection images are shown as follows : 





**Finding the Contours :**

Here, its assumed that the largest contour in the image with exactly four points is the piece of paper to be scanned.
This is also a reasonably safe assumption — the scanner simply assumes that the document to be scanned is the main focus of the image and that the piece of paper has four edges. The contours are sorted by area and only the largest ones are kept. This allows us to only examine the largest of the contours, discarding the rest.


