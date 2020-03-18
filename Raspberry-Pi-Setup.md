# Pi Setup Checklist:

1. Follow [this tutorial](https://wiki.protoneer.co.nz/Raspberry_Pi_CNC_-_Quick_Start_Guide#What_you_will_need_to_get_started) to assemble the Pi + CNC Shield and setup the lastest Raspbian-OS with GRBL Support
2. Attach a Motor Driver + Stepper Motor and test GRBL motor control Works as expected using one of the g-code tools on the pi desktop.
3. [Install fswebcam](https://www.raspberrypi.org/documentation/usage/webcams/) for USB webcams support
4. [Install CMake and OpenCV 4.0.x](https://circuitdigest.com/microcontroller-projects/how-to-install-python-opencv-on-raspberry-pi)
5. [Another Tutorial](https://www.pyimagesearch.com/2019/09/16/install-opencv-4-on-raspberry-pi-4-and-raspbian-buster/) to install OpenCV 4 on **Raspbian Buster**
6. Install libusb: `sudo apt-get install libusb-1.0`
7. Install [pyuvc](https://github.com/pupil-labs/pyuvc) following [those instructions](https://github.com/pupil-labs/pyuvc#dependencies-linux)  

With any problems regarding "pyuvc" the guys at Pupil Labs are very helpful on this [Discord Cahnnel](https://discordapp.com/channels/285728493612957698/446977689690177536)

