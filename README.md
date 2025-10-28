# WORKSHOP-3-Canny-Edge-Detection

# NAME : NITHISHKUMAR S
# REG NO : 212223240109

## Software Required:
Anaconda - Python 3.7

## Algorithm:
### Step1:
Import all the necessary modules for the program.

### Step2:
Load a image using imread() from cv2 module.

### Step3:
Convert the image to grayscale

### Step4:
Using Sobel operator from cv2,detect the edges of the image.

### Step5:

Using Laplacian operator from cv2,detect the edges of the image and Using Canny operator from cv2,detect the edges of the image.

## PROGRAM :
```
import cv2
import matplotlib.pyplot as plt
# Read the image
img = cv2.imread('photo1.jpg',cv2.IMREAD_GRAYSCALE)
# Apply Gaussian blur to reduce noise
blurred =cv2.GaussianBlur(img, (5,5),0)
# Detect edges using Canny
edges = cv2.Canny(blurred, 50, 150) #Adjust threshold values as needed
# Plot the original image and the detected edges
plt.figure(figsize=(10,5))
plt.subplot(121),plt.imshow(img, cmap='gray')
plt.title('Original Image'), plt.axis('off')
plt.subplot(122),plt.imshow(edges, cmap='gray')
plt.title('Detected Edges'), plt.axis('off')
plt.show()

```

## OUTPUT : 

<img width="731" height="427" alt="download" src="https://github.com/user-attachments/assets/d5b7d26a-c854-4ae4-a592-8ba38d2a17dd" />

## RESULT : 
Thus the program of Canny-Edge-Detection is executed sucessfully.

