# Exp-8-Record-THRESHOLDING
## Name : JANANI . D
## Reg no : 212225040142
## Aim
To segment the image using global thresholding, adaptive thresholding and Otsu's thresholding using python and OpenCV.

## Software Required
1. Anaconda - Python 3.7
2. OpenCV

## Algorithm

### Step1:
<br> Import the required libraries such as OpenCV, NumPy and Matplotlib.

### Step2:
<br> Read the input image (diana.jpeg) and convert it into a grayscale image.

### Step3:
<br> Apply Global Thresholding with a fixed threshold value to segment the image.

### Step4:
<br> Apply Adaptive Thresholding to segment the image based on local pixel intensity.

### Step5:
<br> Apply Otsu's Thresholding and display all the results.

## Program

```python

# Load the necessary packages

import cv2
import numpy as np
import matplotlib.pyplot as plt


# Read the Image and convert to grayscale

img = cv2.imread("diana.jpeg")
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)


# Use Global thresholding to segment the image

ret, global_thresh = cv2.threshold(
    gray, 127, 255, cv2.THRESH_BINARY
)


# Use Adaptive thresholding to segment the image

adaptive_thresh = cv2.adaptiveThreshold(
    gray, 255,
    cv2.ADAPTIVE_THRESH_GAUSSIAN_C,
    cv2.THRESH_BINARY,
    11, 2
)


# Use Otsu's method to segment the image

ret2, otsu_thresh = cv2.threshold(
    gray, 0, 255,
    cv2.THRESH_BINARY + cv2.THRESH_OTSU
)


# Display the results

plt.figure(figsize=(12, 8))

plt.subplot(2, 2, 1)
plt.imshow(cv2.cvtColor(img, cv2.COLOR_BGR2RGB))
plt.title("Original Image")
plt.axis("off")

plt.subplot(2, 2, 2)
plt.imshow(global_thresh, cmap="gray")
plt.title("Global Thresholding")
plt.axis("off")

plt.subplot(2, 2, 3)
plt.imshow(adaptive_thresh, cmap="gray")
plt.title("Adaptive Thresholding")
plt.axis("off")

plt.subplot(2, 2, 4)
plt.imshow(otsu_thresh, cmap="gray")
plt.title("Otsu's Thresholding")
plt.axis("off")

plt.tight_layout()
plt.show()


```
## Output

### Original Image


<img width="181" height="235" alt="Screenshot 2026-12-01 123720" src="https://github.com/user-attachments/assets/698d344d-a47c-47f2-ad01-f7ba5ae9a6cf" />




### Global Thresholding


<img width="217" height="257" alt="Screenshot 2026-12-01 123727" src="https://github.com/user-attachments/assets/e7df1883-f9d9-437a-a707-84f309cc6a4e" />




### Adaptive Thresholding

<img width="247" height="282" alt="Screenshot 2026-12-01 123738" src="https://github.com/user-attachments/assets/37353791-43cd-42a9-b4ef-d2a839f88812" />



### Optimum Global Thesholding using Otsu's Method

<img width="190" height="290" alt="Screenshot 2026-12-01 123733" src="https://github.com/user-attachments/assets/0c1615a3-5100-4973-920b-96ab826c56cd" />


## Result
Thus the images are segmented using global thresholding, adaptive thresholding and optimum global thresholding using python and OpenCV.
