# Smart-Driver-Drowsiness-Alert-System-
>>> 
=================================================== RESTART: C:/Users/Dell/AppData/Local/Programs/Python/Python312/sleep_detection.py ==================================================
SLEEP DETECTION PROJECT
Python Libraries Loaded Successfully
>>> 
... import cv2
... 
... camera = cv2.VideoCapture(0)
... 
... while True:
...     ret, frame = camera.read()
... 
...     if not ret:
...         print("Camera not detected")
...         break
... 
...     cv2.imshow("Sleep Detection - Webcam", frame)
... 
...     if cv2.waitKey(1) & 0xFF == ord('q'):
...         break
... 
... camera.release()
... cv2.destroyAllWindows()
