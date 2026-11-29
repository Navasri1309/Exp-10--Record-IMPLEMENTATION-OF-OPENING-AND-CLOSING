# Exp-10-Record-IMPLEMENTATION-OF-OPENING-AND-CLOSING

### NAME : Navasri B
### REG NO : 212225230196

## Aim
To write a Python program using OpenCV to perform morphological Opening and Closing operations on an image.

## Software Required
* Anaconda – Python 3.7
* Jupyter Notebook / VS Code
* OpenCV (cv2)
* NumPy
* 
## Algorithm
### Step 1: Import the required libraries: OpenCV, NumPy, and Matplotlib.

### Step 2: Create or load an input image containing foreground objects.

### Step 3: Display the original input image.

### Step 4: Create a structuring element (kernel) of suitable size.

### Step 5: Morphological Opening

* Apply the Opening operation using cv2.morphologyEx().
* Opening consists of Erosion followed by Dilation.
* Remove small foreground noises while preserving larger objects.
* Display the opened image.

### Step 6: Morphological Closing

* Apply the Closing operation using cv2.morphologyEx().
* Closing consists of Dilation followed by Erosion.
* Fill small holes and gaps within foreground objects.
* Display the closed image.

## Program :

```
import cv2
import numpy as np
import matplotlib.pyplot as plt
```
```
# Create a blank image
image = np.zeros((500, 500, 3), dtype=np.uint8)
```
```
# Add text on the image using cv2.putText
font = cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(image, 'Navasri', (100, 250), font, 1, (255, 255, 255), 2, cv2.LINE_AA)
```
```
# Create a simple square kernel (3x3)
kernel = np.ones((3, 3), np.uint8)
```
```
# Display the input image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB for displaying
plt.title("Input Image with Text")
plt.axis('off')
```
```
# Opening is erosion followed by dilation
opened_image = cv2.morphologyEx(image, cv2.MORPH_OPEN, kernel)
```
```
# Display the result of Opening
plt.imshow(cv2.cvtColor(opened_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Opening Operation")
plt.axis('off')
```
```
# Closing is dilation followed by erosion
closed_image = cv2.morphologyEx(image, cv2.MORPH_CLOSE, kernel)
```
```
plt.imshow(cv2.cvtColor(closed_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("closed Operation")
plt.axis('off')
```

## Output
### 1. Original Image:

<img width="582" height="447" alt="image" src="https://github.com/user-attachments/assets/0f4d9572-f91c-4f02-bfe3-53417e287822" />


### 2. Opening Operation:

<img width="595" height="456" alt="image" src="https://github.com/user-attachments/assets/e3b7937b-1087-4891-9b94-b70bc62554cb" />


### 3. Closing Operation :

<img width="591" height="460" alt="image" src="https://github.com/user-attachments/assets/cdc6b522-cbfd-4159-b5b7-6bc736310c6b" />


## Result
Thus, the morphological operations Opening and Closing are successfully implemented using Python and OpenCV.
