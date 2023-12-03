# Overview
The goal of this project is to detect motion via usb camera and log the times when motion has started or stopped. A client can connect to the camera server via LAN and receive the log of motion. The camera will be connected to the RaspberryPi. The camera is continually looking for motion and logs every motion event. When the client connects, it will receive the information the camera has logged 

![image](https://github.com/cu-ecen-aeld/final-project-lizzyhllrn/assets/80609206/1bff4282-37d2-4a1a-944d-00c0075cf047)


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
* initialization scripts
* threads & synchronization 

# New Content
* buildroot for RaspberryPi 4
* NTP for buildroot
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
