# Overview
The goal of this project is to detect motion in a specific area of interest from a camera stream and notify a client of detected motion via a socket connection. The camera will be connected to the RaspberryPi. When the client connects, it will send information about the area of interest to the RaspberryPi server. When motion is detected in the area of interest, the server will alert that client that movement is detected. 
![image](https://github.com/cu-ecen-aeld/final-project-lizzyhllrn/assets/80609206/7c01ddcc-ed58-487c-9e2e-1f932524cf49)


# Target Build System
The target build system will be buildroot for both the client and the server

# Hardware Platform
* RaspberryPi 4 - my own
* C920x Pro Logitech Camera

# Open Source Projects Used
* [OpenCV](https://opencv.org/)  - for image processing
** [motion tracking with OpenCV](https://gist.github.com/six519/6d2beee53038ebe8abd98063abfdad86)

# Previously Discussed Content
* custom Linux images using buildroot
* socket applications

# New Content
* buildroot for RaspberryPi 4
* Linux networking
* motion detection using OpenCV

# Shared Material
* aesdsocket application
* build.sh, saveconfig.sh sockettest.sh scripts
* previous [OpenCV in Buildroot](https://github.com/cu-ecen-aeld/final-project-chwe3468/wiki/OpenCV-in-Buildroot) implementation: 

# Source Code Organization
Buildroot Repository will be hosted at: https://github.com/cu-ecen-aeld/final-project-lizzyhllrn

Application code will be hosted in in a repository at: https://github.com/cu-ecen-aeld/assignments-3-and-later-lizzyhllrn

# Schedule Page
[Schedule](https://github.com/users/lizzyhllrn/projects/1/views/1?groupedBy%5BcolumnId%5D=65367320)
