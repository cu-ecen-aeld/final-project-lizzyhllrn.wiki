# Overview
I completed this project solo. All work referenced in [Project Overview](https://github.com/cu-ecen-aeld/final-project-lizzyhllrn/wiki/Project-Overview) was my contribution to project. This included:
- configuring Buildroot to compile for RaspberryPi4
- Modifying aesdsocket to fit project needs
- adding motion detection (in capture.cpp) using OpenCV 
- Updating makefiles to include OpenCV libraries and link motion detection into executable
- Configuring buildroot to enable OpenCV and NTP (for accurate timestamping)

# Video Outline
[Video here](https://drive.google.com/drive/folders/1nOYWEpSTqovJCjA_dssjtEDOkIspE9AB?usp=sharing)

The video demonstrates:
- System set-up
- Initialization of RPi4
- Motion detection
- Connection of client
- Reception of motion log

# Challenges
My most difficult challenge when implementing this project were:

- Configuring buildroot to enable OpenCV. I had many issues trying to cross-compile for the RPi with the OpenCV application, I found (eventually) I was not linking the libraries correctly in the Makefile. 

- Getting qemu to work with RPi4. In reading documentation, it seemed that RPi4 wasn't supported as a qemu machine. I tried using the virtual machine to substitute but ultimately did not have much success and ended up testing right on hw. Most of my errors showed up in the cross-compile steps anyway

- Getting the threshold right for the motion detection algorithm. I have the camera facing my living room. While it could detect motion up close, I had to play a lot with the threshold to detect motion further out. I also had difficulties determining how to tell when a person had stopped moving

# Lessons Learned
The most important topics I learned from this project were:

- Much better understanding of all the capabilities of buildroot. In this project, I spent a lot of time in the Menuconfig and was very impressed with all the functionality that you can include by defining in the buildroot config. Opencv was just one of many opensource libraries already supported (and even OpenCV4 which was indicated to not be working on a previous semester's project).  

- Environment set up is key. If I had spend some more time thinking about my development environment on my PC vs. was buildroot was seeing, I would have been able to track down my dependent library issue a lot sooner. 

