# Overview
This page provides an overview of Maitreyee's contribution to the AESD Final Project


# Video Link
The video can be found here : https://youtu.be/YErnGDvLZIA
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
* Some X-apps like xedit were leading to segmentation fault.
* GPIO Ultrasonic sensor calibration took time.

## Lessons Learned
The most important topics I learned from this project were:
* This project taught me a lot about buildroot ,X-server and X-client .
* While enabling support or X-client I faced various errors for login as I wasn't using proper arguments. To understand the working of X11 protocol I installed raspbian image and figured out the working of the protocol.
* I realized for my X-server to be able to run graphics I had to enable graphics driver for the kernel in linux-make menuconfig. For x11 apps only framebuffer drivers are required.
* The Xedit app used as GUI to view files is dependednt on the utility bitmaps to convert vs2 string to pixels.
* The X-server when built from buildroot was installing the modules S40xorgsupport and S90xdm which lead to a blank screen as these modules were loaded before the graphics driver and started the x server. I was able to solve the issue by manually deleting these files and using the command startx.
* I also learned that if we change anything in make menu-config toolchain, to see the changes applied we need to perform make clean and make again. However, turning on the compiler caching helps in these scenarios.
* This project taught me to figure out the dependencies and fully understand the working of x-server and x-client.

