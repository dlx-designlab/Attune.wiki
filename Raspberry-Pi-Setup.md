# Pi Setup Checklist:

1. Follow [this tutorial](https://wiki.protoneer.co.nz/Raspberry_Pi_CNC_-_Quick_Start_Guide#What_you_will_need_to_get_started) to assemble the Pi + CNC Shield and setup the lastest Raspbian-OS with GRBL Support
2. Configure all Raspbian OS Settings:
    * Check filesystem was properly expanded and is matching the SD card size: `df -h`
    * Install latest updates
    * Setup Wifi connection
    * Change default password to "attune2020"
3. Attach a Motor Driver + Stepper Motor and test GRBL motor control Works as expected using one of the g-code tools on the pi desktop.
4. Install [pyuvc](https://github.com/pupil-labs/pyuvc) following [those instructions](https://github.com/pupil-labs/pyuvc/issues/62#issuecomment-603061122)  
5. [Install OpenCV 4](https://www.pyimagesearch.com/2019/09/16/install-opencv-4-on-raspberry-pi-4-and-raspbian-buster/) Pay close attention to all the steps, some you can skip as you already did them in step 3
6. Attach a G-Scope to the Pi
7. Download and run the [uvc-test.py](https://github.com/dlx-designlab/Attune/blob/Python_CV_Tests/YurisTests/uvc-test.py) example to check OpenCV and pyuvc were installed correctly
8. [Configure the Pi as an Access Point](https://www.raspberrypi.org/documentation/configuration/wireless/access-point.md) 
9. [Cloning the SD Card](https://beebom.com/how-clone-raspberry-pi-sd-card-windows-linux-macos/)

## Access the Pi via SSH
* Connect to the Pi WiFi Hotspot (default ssid: scopPi)
* Open a terminal and type in: `ssh pi@192.168.4.1`

## Downloading Captured Image files from the Pi
* Connect to the Pi WiFi Hotspot (default ssid: scopPi)
* Open a terminal window and CD to the directory you want to download the files to (for example `cd ~/Downloads`)
* To download all the captured images stored on the Pi, Type in:  
 `scp -r pi@192.168.4.1:~/Projects/Attune/scope_control_app/static/captured_pics local-copy-of-folder-name`
* If you want to download the images of a specific user add his UUID to the Path:  
 `scp -r pi@192.168.4.1:~/Projects/Attune/scope_control_app/static/captured_pics/ABCD1234 local-copy-of-folder-name`

