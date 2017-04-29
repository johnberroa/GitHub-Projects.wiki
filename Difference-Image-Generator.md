# **Difference Image Generator**
*Difference Image Generator* generates a difference image, used in computer vision contexts to look for motion or changes in illumination.  It can create both a regular difference image (between 2 images), and a cumulative difference image (over many images).

## How To Implement
To use this code to generate difference images, create a folder in the directory that this file is in called "images".  Name each image according to the following convention:

*"name (count)"*

where "name" is the name of the image, and count is the index, starting at 0.  For example:
dolphin (0)
dolphin (1)
dolphin (2)
etc.

## The Code
Each difference image calculation comes with an epsilon parameter which determines how sensitive the algorithm is to different pixel levels.  This, along with which method, plotting, and weighting of the CDI can be controlled by the user. 
 Below is the function documentation for the code.

### getFileInfo
This function returns the image sizes so that a numpy array can be created of proper dimensions in order to load in all images.

### rgb2gray
Converts a RGB image to grayscale.  Retrieved from [here](http://stackoverflow.com/questions/12201577/how-can-i-convert-an-rgb-image-into-grayscale-in-python).

### cumulWeighting
This function returns the weights list for the cumulative difference image.  If the user wants the last image to be more prominent than the earlier motion, send this function True.  Otherwise, it equally weights each image.

### showSteps
This function plots the images of each step in the cumulative difference image for interest/debugging purposes.

### simpleDifference
Returns the simple difference image.  It subtracts the second image from the first.

### cumulativeDifference
Returns the cumulative difference image.  It adds up the differences in the images over the sequence, and will weight the latest image more if desired so that it is brighter.