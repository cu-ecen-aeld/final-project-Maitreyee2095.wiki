# Overview
This page provides an overview of Disha's contribution to the AESD Final Project

# Video Outline

The video covers:
* Setup of Buildroot on Raspberry Pi 3B
* X-Server integration for buildroot
* X-Client integration for buildroot
* Integration of I2C Accelerometer sensor
* Integration of GPIO Ultrasonic sensor

## Challenges
The most challenging parts in this project for me was:

* X-Client Implementation :There was no document as such present so I had a very hard time to figure out what packages to use and how to enable them it took me time to figure them out.
* X-server Implementation there was no documentation or X-server implementation on buildroot rpi.
* X-server was initially leading to a blank screen.
* Some X-apps like  xedit were leading to segmentation fault.
* GPIO Ultrasonic sensor calibration took time.


The most important topics I learned from this project were:
* This project taught me a lot about buildroot and X-server and X-client 
* Working with Buildroot, I learned that if we change anything in make menu-config toolchain, to see the changes applied we need to perform make clean and make again. However, turning on the compiler caching helps in these scenarios.