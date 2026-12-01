# canny-edge-detection
# Name:Pradeep.M
# Reg No:212225220071
# aim:
to detect the image cannay edge
# objective
To implement the Canny Edge Detection algorithm using OpenCV in Python.
1. To read and process the input image.
2. To convert the image into grayscale format.
3. To reduce image noise using Gaussian Blur.
4. To detect edges using the Canny Edge Detection technique.
5. To display the final edge-detected image and identify object boundaries.

# program:
```
import cv2
import matplotlib.pyplot as plt
img = cv2.imread("C:/Users/acer/Downloads/Qno. 1.jpg.jpeg",cv2.IMREAD_GRAYSCALE)
blurred =cv2.GaussianBlur(img, (5,5),0)
edges = cv2.Canny(blurred, 50, 150) 
plt.figure(figsize=(10,5))
plt.subplot(121),plt.imshow(img, cmap='gray')
plt.title('Original Image'), plt.axis('off')
plt.subplot(122),plt.imshow(edges, cmap='gray')
plt.title('Detected Edges'), plt.axis('off')
plt.show()
```
# output:
<img width="862" height="421" alt="Screenshot 2026-12-01 215442" src="https://github.com/user-attachments/assets/67cf12ee-70ac-4df2-aafe-ae3534d713cb" />

