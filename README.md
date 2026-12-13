# Canny-Edge-Detection

### Aim

To write and execute a program to detect edges in a digital image using the Canny Edge Detection algorithm and analyze the effect of Gaussian smoothing and hysteresis thresholding on edge extraction.

### Equipment / Software Required

• Hardware: Personal Computer / Laptop (Intel Core i3 or above, minimum 4 GB RAM)
• Software: Anaconda Navigator / Jupyter Notebook (or Python 3.x IDE)
• Libraries: OpenCV (cv2), NumPy (numpy), and Matplotlib (matplotlib)
• Input Data: A sample digital grayscale or RGB image (.jpg or .png)

### Procedure

1. Import Libraries: Launch Jupyter Notebook in your Python environment and import cv2 and matplotlib.pyplot.
2. Read the Image: Load the target image from your working directory using cv2.imread().
3. Convert to Grayscale: Convert the loaded BGR image into a single-channel grayscale image using cv2.cvtColor(image, cv2.COLOR_BGR2GRAY) so intensity gradients can be computed accurately.
4. Noise Reduction (Gaussian Smoothing): Apply a Gaussian blur (cv2.GaussianBlur()) with a suitable kernel size (e.g., 5 × 5) to suppress high-frequency noise that could cause false edges.
5. Apply Canny Edge Detector: Pass the smoothed grayscale image into cv2.Canny(blurred_img, threshold1, threshold2) by specifying the lower and upper hysteresis threshold values (e.g., 100 and 200):
	• Gradients above threshold2 are classified as strong edges.
	• Gradients below threshold1 are discarded.
	• Gradients between threshold1 and threshold2 are retained only if connected to strong edges.
6. Display and Compare: Plot the original image, grayscale image, and final binary edge map side by side using matplotlib.pyplot to observe the extracted boundaries.

### Program:

```
import cv2
import matplotlib.pyplot as plt
img = cv2.imread('me.jpg',cv2.IMREAD_GRAYSCALE)
blurred =cv2.GaussianBlur(img, (5,5),0)
edges = cv2.Canny(blurred, 50, 150) 
plt.figure(figsize=(10,5))
plt.subplot(121),plt.imshow(img, cmap='gray')
plt.title('Original Image'), plt.axis('off')
plt.subplot(122),plt.imshow(edges, cmap='gray')
plt.title('Detected Edges'), plt.axis('off')
plt.show()
```

### Output:

<img width="968" height="532" alt="image" src="https://github.com/user-attachments/assets/2ea27e6a-d814-47f9-80dc-444bc8a912b1" />

### Result

Thus, the Canny Edge Detection algorithm was successfully implemented and executed on the given input image. The output binary edge map accurately highlighted sharp object boundaries with single-pixel thickness while effectively suppressing background noise.
