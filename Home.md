# Welcome to the Attune Project Wiki
See some details about the project specs and guidelines below
![Prototype v1 pic](https://github.com/dlx-designlab/Attune/blob/master/img/device-final-assembly.JPG)

# Hardware

## Jetscope Operation Manual
Click the thumbnail below to view the video:  
[![Jetscope Manual](https://img.youtube.com/vi/KwEPPjL5W6o/0.jpg)](https://youtu.be/KwEPPjL5W6o)

## Microscope
* [Genie Tech G-Scope](http://www.genie-tech.co.kr/document/english/product/G-SCOPE.php)
* [G-Scope Stand](http://www.genie-tech.co.kr/document/english/product/G-SCOPE_STAND.php)

## Arduino
[Arduino CNC Shield](https://blog.protoneer.co.nz/arduino-cnc-shield/)  
**Important:**
Check the shield version as the Z-Limit and the Spindle enable pins might be flipped.
If you board has Z-Limit on pin 11 make sure to comment out  
`#define VARIABLE_SPINDLE `  
In the **config.h** file in the GRBL library

## Raspberry Pi & Nvidia Jetson
[Raspberry Pi CNC Shield](https://wiki.protoneer.co.nz/Raspberry_Pi_CNC)
[Raspberry Pi](https://www.raspberrypi.org/)
[Jetson Xavier NX Developer Kit](https://developer.nvidia.com/embedded/jetson-xavier-nx-devkit)

## Sensors
* [TOF Sensor](https://www.adafruit.com/product/3316)
* [Temperature Sensor](https://www.adafruit.com/product/1748)

To make sure the sensors are detected on the Raspberry, run this command : 
`i2cdetect -q -y 1 `
([Issue](https://github.com/raspberrypi/bookworm-feedback/issues/263))

## Motors
* [Nema8 Stepper 2x2x4cm ](https://www.omc-stepperonline.com/nema-8-bipolar-1-8deg-1-4ncm-1-98oz-in-0-2a-20x20x28mm-4-wires-8hs11-0204s)
* [Stepper Drivers - DRV8825](https://www.pololu.com/product/2133)
* [Adjusting the Vref of the Driver](https://zerotohero.engineering/setting-vref-for-drv8825-and-a4988-motor-drivers/)

# Software / Firmware
## GRBL
See [GRBL Page](https://github.com/dlx-designlab/Attune/wiki/GRBL) for more info

## Microscope Control
* [G-Scope Firmwares and Uploader](https://drive.google.com/drive/u/0/folders/1rbuHPXCD_8iMz7jaTIC8zG0RAdadoAn5)
* Node.js Based [UVCC](https://www.npmjs.com/package/uvcc)
* [Python UVC Library](https://github.com/pupil-labs/pyuvc)
* [RaspberryPi Webcam](https://www.raspberrypi.org/documentation/usage/webcams/)
* [Linux V4L2-CTL](https://www.kurokesu.com/main/2016/01/16/manual-usb-camera-settings-in-linux/)
* [v4l2-ctl Manual](https://www.mankier.com/1/v4l2-ctl)

