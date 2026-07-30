# Image Capture and Video Processing Using OpenCV
---
## Aim
To write a Python program using OpenCV to capture an image from the webcam and perform the following operations:
1. Write the frame as a JPG file  
2. Display the video  
3. Display the video by resizing the window  
4. Rotate and display the video  
---
## 🛠️ Software Used
- Anaconda – Python 3.7  
- Jupyter Notebook / VS Code  
- OpenCV (`cv2`)  
---
## ⚙️ Algorithm
### Step 1:
Import the required libraries and initialize the webcam using `cv2.VideoCapture()`.
### Step 2:
Capture frames continuously from the webcam.
### Step 3:
Save a frame as a JPG image using `cv2.imwrite()`.
### Step 4:
Display the live video stream using `cv2.imshow()`.
### Step 5:
Resize the frame and rotate it using OpenCV functions, then display the processed frames.
---
## 💻 Program
### Developed By:
**Name:** Sabarish A  
### Register No:
212225230232  
---

### i) Write the frame as JPG file
```python
import cv2
import matplotlib.pyplot as plt
from IPython.display import clear_output
import time
```

```python
cap = cv2.VideoCapture(0)
ret, frame = cap.read()
if ret:
    cv2.imwrite("captured_frame.jpg", frame)
cap.release()
```

```python
captured_image = cv2.imread('captured_frame.jpg')
```

```python
plt.imshow(captured_image[:,:,::-1])
plt.title('Captured Frame')
plt.axis('off')
plt.show()
```

### ii) Display the video
```python
cap = cv2.VideoCapture(0)

for i in range(50):
    ret, frame = cap.read()
    if not ret:
        break
    frame_rgb = cv2.cvtColor(frame, cv2.COLOR_BGR2RGB)
    clear_output(wait=True)
    plt.imshow(frame_rgb)
    plt.axis('off')
    plt.show()
    time.sleep(0.05)

cap.release()
```

### iii) Display the video by resizing the window
```python
cap = cv2.VideoCapture(0)

for i in range(50):
    ret, frame = cap.read()
    if not ret:
        break
    resized_frame = cv2.resize(frame, (100, 150))  # Resize to 320x240
    frame_rgb = cv2.cvtColor(resized_frame, cv2.COLOR_BGR2RGB)
    clear_output(wait=True)
    plt.imshow(frame_rgb)
    plt.axis('off')
    plt.show()
    time.sleep(0.05)

cap.release()
```

### iv) Rotate and display the video
```python
cap = cv2.VideoCapture(0)

for i in range(50):
    ret, frame = cap.read()
    if not ret:
        break
    rotated_frame = cv2.rotate(frame, cv2.ROTATE_90_CLOCKWISE)
    frame_rgb = cv2.cvtColor(rotated_frame, cv2.COLOR_BGR2RGB)
    clear_output(wait=True)
    plt.imshow(frame_rgb)
    plt.axis('off')
    plt.show()
    time.sleep(0.05)

cap.release()
```

---
## Output
### i) Write the frame as JPG image
  <img width="654" height="514" alt="image" src="https://github.com/user-attachments/assets/4cb1f028-3fb1-4e56-b1f1-472f21ba614f" />

### ii) Display the video
  <img width="602" height="447" alt="image" src="https://github.com/user-attachments/assets/b12f6878-c6e9-45e4-b781-9d608dc2ce75" />

### iii) Display the video by resizing the window
Video is shown in resized resolution (100 × 150)
<img width="326" height="468" alt="image" src="https://github.com/user-attachments/assets/eb10aa29-7521-4f2b-a2de-2a83a907e8fd" />

### iv) Rotate and display the video
Video is displayed after rotation (90° clockwise)
<img width="367" height="469" alt="image" src="https://github.com/user-attachments/assets/1cb3ff4e-55b9-4e3d-8d74-b7c23d58ded3" />

---
## Result
Thus, the image is successfully captured from the webcam and various video processing operations such as saving, displaying, resizing, and rotating are performed using OpenCV.
