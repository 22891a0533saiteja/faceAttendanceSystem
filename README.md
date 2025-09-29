# Face Recognition Attendance System  

A Python-based **Face Recognition Attendance System** that marks student attendance automatically using a webcam and Firebase as a backend.  

## 🚀 Features  
- Real-time face detection and recognition using [face_recognition](https://github.com/ageitgey/face_recognition).  
- Student data stored in **Firebase Realtime Database**.  
- Student images stored in **Firebase Storage**.  
- Attendance automatically updated with **last attendance time** and **total count**.  
- Overlay UI using **cvzone + OpenCV**.  

## 📂 Project Structure  

📁 FaceAttendanceSystem
│-- 📁 Images/ # Folder with student images
│-- 📁 Resources/ # UI resources (background, mode images)
│-- Main.py # Main script to run attendance system
│-- EncodeGenerator.py # Script to encode student images & upload to Firebase
│-- AddDatatoDatabase.py # Script to add initial student data to Firebase
│-- EncodeFile.p # Pickle file storing encodings & IDs
│-- README.md # Project documentation
│-- .gitignore # Ignore serviceAccountKey.json & other sensitive files


Please make sure add your images and resources by creating the folders

