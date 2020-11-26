# Setup:
## Requirements:
1. Nvidia Jetson Nano Dev Kit Board
2. SD Card (min 32gb)
3. Power Supply (5V 2 Amps Min)
4. Good quality USB cable
5. [Genie Tech G-Scope](http://www.genie-tech.co.kr/document/english/product/G-SCOPE.php)
6. For the full assembly instructions and BOM see [Scan-Stations Page](https://github.com/dlx-designlab/Attune/wiki/Scan-Sations)

## Using a preconfigured SD card Image:
1. Download the latest Zip from [here](https://drive.google.com/drive/u/1/folders/1cELx0-HEcCIOkqIG0UstH8CTW5VAcIql) and Extract the IMG file inside  
2. [Write The IMG file to an SD card](https://www.raspberrypi.org/documentation/installation/installing-images/) (16GB or bigger)
3. Insert the card into the Jetson
3. Upon 1st boot make sure to expand the file-system. The Pi should do it automatically, so keep attention to the terminal log)
4. Check the file-system was expanded to accommodate all the space available on the SD card:  
`df -h`
6. Update the WiFi-AP SSID to correspond with Attached the GScope number:  
`sudo nano /etc/hostapd/hostapd.conf`  
update the `ssid=scoPi_##` line and save the file
7. Reboot the Jetson
8. Check everything works as expected:
    - The scope_control_app starts upon boot - GScope Light goes on and the screen says "Capillary"
    - WiFi-AP "**scoPi_##**" is Available
    - Connection to http://192.168.4.1:8000  works from another device (phone or laptop)

## Fresh Install Step by Step:
**Please note:** this might take several hours as multiple libraries need to be downloaded/compiled:
1. Follow [this tutorial](https://developer.nvidia.com/embedded/learn/getting-started-jetson) to set-up the Jetson (Nano/Xavier) Dev Kit.
2. During / After setup:  
    * **IMPORTANT**: Set Username to "attune", Password to "attune2020", Computer Name to "attune-jetson"
    * After the install check filesystem was properly expanded and is matching the SD card size: `df -h`
3. Attach and setup a Wifi dongle + internet connection
4. Adjust  OS Sleep and Power settings:  
    * Settings > Power: Don't Suspend
    * Settings > Brightness & Lock: Never Turn the Screen Off, Lock Off, Don't require a password when waking from suspend
    * Set Jetson Power Mode (Xavier NX only):
        ```
        sudo nvpmodel -m 2
        sudo jetson_clocks
        ```
4. Install latest OS updates: `sudo apt-get update && sudo apt-get upgrade`
5. Run the following commands to install dependencies required for YOLOv4 (based on [this post](https://jkjung-avt.github.io/setting-up-xavier-nx/)):
    * Set proper environment variables:
        ```
        mkdir ${HOME}/Projects
        cd ${HOME}/Projects
        git clone https://github.com/jkjung-avt/jetson_nano.git
        cd jetson_nano
        ./install_basics.sh
        source ${HOME}/.bashrc
        ```
    * Install dependencies for python3 OpenCV
        ```
        sudo apt-get install -y build-essential make cmake cmake-curses-gui git g++ pkg-config curl libfreetype6-dev libcanberra-gtk-module libcanberra-gtk3-module
        sudo apt-get install -y python3-dev python3-testresources python3-pip
        sudo pip3 install -U pip Cython
        ```
    * This script will take quite a while to execute (~1h):
        ```
        cd ${HOME}/Projects/jetson_nano
        ./install_protobuf-3.8.0.sh
        ```
    * Install numpy and matplotlib.  
      **Ignore NumPy version error** as it will be upgraded in the next step  
        `sudo pip3 install numpy matplotlib`

    * Install Tensorflow:
        ```
        sudo apt-get install -y libhdf5-serial-dev hdf5-tools libhdf5-dev zlib1g-dev zip libjpeg8-dev liblapack-dev libblas-dev gfortran
        sudo pip3 install -U pip testresources setuptools
        sudo pip3 install -U numpy==1.16.1 future mock h5py==2.10.0 keras_preprocessing keras_applications gast==0.2.2 futures pybind11
        sudo pip3 install --pre --extra-index-url https://developer.download.nvidia.com/compute/redist/jp/v44 tensorflow==1.15.2
        ```
7. Install **v4l2** (a tool to control USB video devices):  
    ```
    sudo adduser $USER dialout
    sudo apt-get install v4l-utils
    ```
8. Reboot the Jetson, Connect the G-Scope and check it's being recognized:  
    `v4l2-ctl --list-devices --list-formats`
9. Install **pyUVC** (a python library to control USB video devices):  
    - Install libusb 1.0-0-dev:  
      `sudo apt-get install libusb-1.0-0-dev`
    - Change to your Downloads directory:  
      `cd ~/Downloads`
    - Install **G-Scope Adapted version of libuvc**:
      ```
      git clone https://github.com/yurikleb/libuvc
      cd libuvc/
      mkdir build
      cd build
      cmake ..
      make && sudo make install
      sudo ldconfig
      ```  
    - Go back to your Downloads Folder: `cd ~/Downloads`
    - Install libjpeg-turbo:
      ```
      wget -O libjpeg-turbo.tar.gz https://sourceforge.net/projects/libjpeg-turbo/files/1.5.1/libjpeg-turbo-1.5.1.tar.gz/download
      tar xvzf libjpeg-turbo.tar.gz
      cd libjpeg-turbo-1.5.1/
      ./configure --with-pic --prefix=/usr/local
      sudo make install
      sudo ldconfig
      ```
    - Set UDEV rules:
      ```
      echo 'SUBSYSTEM=="usb",  ENV{DEVTYPE}=="usb_device", GROUP="plugdev", MODE="0664"' | sudo tee /etc/udev/rules.d/10-libuvc.rules > /dev/null  
      sudo udevadm trigger
      ```
    - Go back to your Downloads Folder: `cd ~/Downloads`
    - Install pyUVC:
      ```
      git clone https://github.com/pupil-labs/pyuvc.git
      cd pyuvc/
      sudo python3 setup.py install
      ```
    - Attach the G-Scope and run the example file to confirm pyuvc was installed and works:  
      `sudo python3 example.py`

10. Download and test our **custom YOLOv4** Model with the G-Scope:
    * Install dependencies:
        ```
        sudo pip3 install onnx==1.4.1  
        cd ${HOME}/Projects
        git clone https://github.com/dlx-designlab/tensorrt_demos.git
        cd tensorrt_demos/ssd
        ./install_pycuda.sh
        cd ${HOME}/Projects/tensorrt_demos/plugins
        make
        ```
    * Download our YOLO Capillary Apex Detector model
        ```
        cd ${HOME}/Projects/tensorrt_demos/yolo
        ### For Jetson Xavier NX:
        wget https://github.com/dlx-designlab/Attune/blob/Python_CV_Tests/apex_detector/yolov4-tiny-custom-416.trt?raw=true -O
        ### For Jetson Nano:
        wget https://github.com/dlx-designlab/Attune/blob/Python_CV_Tests/apex_detector/yolov4-tiny-custom-416.trt?raw=true -O
        ```
    * Test the model (you will need to have the G-Scope connected):
        ```
        {HOME}/Projects/tensorrt_demos/
        python3 trt_yolo.py --usb 0 -m yolov4-tiny-custom-416 -c 1
        ```

11. [Download](https://code.visualstudio.com/download) and install VS-Code (.deb ARM64 version)  

12. Install a few more required dependencies:  
    * Flask web application framework:  
    `sudo pip3 install flask`  
    * File management libraries:  
    `sudo pip3 install pyfolder pyzip`  
    * I2C libraries for communication with the TMP and TOF sensors:  
    `sudo pip3 install adafruit-circuitpython-vl6180x adafruit-circuitpython-mlx90614`  
    * Python Image Processing library (for gabor kernel focusing):  
        `sudo pip3 install scikit-image`  
        or  
        ```
        cd ~/Downloads
        git clone https://github.com/scikit-image/scikit-image.git
        sudo pip3 install -e scikit-image/
        ```

13. Install pyexiv2 (a python library to manage image metadata)
    ```
    cd ~/Downloads
    git clone https://github.com/mcmclx/py3exiv2.git
    sudo apt-get install -y python-all-dev
    sudo apt-get install -y libexiv2-dev
    sudo apt-get install -y libboost-python-dev
    sudo apt-get install -y g++
    cd  py3exiv2
    python3 configure.py
    ./build.sh
    sudo ./build.sh -i
    ```

14. Install Nona for panorama stitching: `sudo apt-get install hugin-tools`

15. **IMPORTANT:** Before running the scope-control-app make sure to [configure GRBL](https://github.com/dlx-designlab/Attune/wiki/GRBL) and check motors move and behave as expected

16. Clone the "scope_pi_app" branch of this repo:  
`cd ~/Projects/`  
`git clone --single-branch --branch scope_pi_app https://github.com/dlx-designlab/Attune.git`

17. Try running the scope control app:  
`cd ~/Projects/Attune/scope_control_app`  
`flask run`  

18. Open a browser and navigate to: http://localhost:8000/  
If everything was installed correctly you should see the video feed from the scope (G-Scope light should turn on) and be able to adjust the scope controls.

19. Setup a server and make the "scope_control_app" run Automatically when the Jetson boots up:  
`sudo apt-get install supervisor`  
`pip3 install gunicorn`    
  
    create a new config file for the "scope_control_app":   
    `sudo nano /etc/supervisor/conf.d/scope_app.conf`  
  
    Input the following settings and save the file:  
    ```
    [program:scope_app]
    command=/home/attune/.local/bin/gunicorn -b 0.0.0.0:8000  --workers=1 --threads=4 app:APP
    directory=/home/attune/Projects/Attune/scope_control_app
    user=attune
    autostart=true
    autorestart=true
    stopasgroup=true
    killasgroup=true
    ```  
  
    Shutdown the Jetson:  
    `sudo shutdown now`

    **IMPORTANT:** It's best to shut down and unplug the Jetson from power for a few seconds to ensure full system reset, as we experienced cases in which the G-Scope connection would not reset after a "soft reboot", blocking a new instance of the "scope_control_app" from auto-launch.

    Upon reboot the "scope_control_app" should be launched, the GScope Light should turn on and the GScope screen should read "Capillary".  
    Connect to the WiFi Access Point "jetscope_##" from any device, open google chrome and navigate to http://192.168.4.1:8000  
    On a Mobile phone, you can select to [Add to Home Screen](https://youtu.be/XhZYL-1Prt8) so it works like any other App on your device.  

20. Configure the Jetson as a hotspot: 
    * In the status bar, click: Wifi > Network Connections (or run `sudo nm-connection-editor`)
    * Select "Hotspot" > Connection Settings Button
    * Update the settings to:  
    ```
    General: Automatically Connect to this network when it is available + All users can connect to this network
    SSID: jetscope_## (change ## to the device number)
    Mode: Hotspot
    Band: 2.4 GHz
    Wi-Fi Security: None
    IPv4: Address: 192.168.4.1 Netmask: 24
    ```
    * Disable "Auto Connect" for all other WiFi networks
    * You can also toggle between hot-spot mode and regular WiFi connection by listing all the networks:  
    `nmcli con show`  
    And setting the default network via:  
    `nmcli con mod <connection-name> connection.autoconnect yes`

21. [Enable/Check SSH connection works](#access-the-jetson-via-ssh)

22. Make the Jetson boot into CLI: `sudo systemctl set-default multi-user.target`

23. Save your current setup in an IMG file: [Cloning the SD Card](https://beebom.com/how-clone-raspberry-pi-sd-card-windows-linux-macos/)  
The backup IMG will be quite big (same size as the SD card), shrink it using this [handy script](https://github.com/Drewsif/PiShrink)

# Maintenance 

## Useful Commands
* Disable boot to GUI: `sudo systemctl set-default multi-user.target`
* Enable boot to GUI: `sudo systemctl set-default graphical.target`
* Launch GUI: `sudo systemctl start gdm3.service`
* Start/Stop "scope-control-app" via supervisorcontrol: `sudo supervisorctl start/stop scope_app`

## Access the Jetson via SSH
* From your laptop, connect to the Jetson WiFi Hotspot (ssid: jetscope_##)
* Open a terminal and type in: `ssh attune@192.168.4.1` or `ssh pi@raspberrypi.local`
* U: attune  
P: attune2020  

**Please note:** If you are trying to connect to several different jetscope stations from the same computer you might get an SSH Key Warning or Error!  
In such case remove the cached keys for the address you are trying to connect to:  
`ssh-keygen -R 192.168.4.1` or `ssh-keygen -R attune-jetson.local`

## Downloading Captured Image files from the Jetson
* Connect to the Pi WiFi Hotspot (default ssid: jetscope_##)
* Open a terminal window and CD to the directory you want to download the files to (for example `cd ~/Downloads`)
* To download all the captured images stored on the Pi, Type in:  
 `scp -r pi@192.168.4.1:~/Projects/Attune/scope_control_app/static/captured_pics local-copy-of-folder-name`
* If you want to download the images of a specific user add his UUID to the Path:  
 `scp -r pi@192.168.4.1:~/Projects/Attune/scope_control_app/static/captured_pics/ABCD1234 local-copy-of-folder-name`

## Update Default Scope Settings
1. [Connect to the Pi via SSH](https://github.com/dlx-designlab/Attune/wiki/Raspberry-Pi-Guide#access-the-pi-via-ssh)
2. The default capture settings are saved inside the "scope_settings.json" file:  
`sudo nano ~/Projects/Attune/scope_control_app/scope_settings.json `
3. Update the settings and save the file
4. Reboot the Pi


# ↓↓↓ OLD Instructions ↓↓↓
  
1. Follow [this tutorial](https://wiki.protoneer.co.nz/Raspberry_Pi_CNC_-_Quick_Start_Guide#What_you_will_need_to_get_started) to assemble the Pi + CNC Shield and setup the lastest Raspbian-OS with GRBL Support
3. Attach a Motor Driver + Stepper Motor and test GRBL motor control Works as expected using one of the g-code tools on the pi desktop.
4. Install CMake, and [pyuvc](https://github.com/pupil-labs/pyuvc) following [those instructions](https://github.com/pupil-labs/pyuvc/issues/62#issuecomment-603061122)  
**IMPORTANT:** when installing `libuvc` use the modified version compatible with the G-Scope:  
`git clone https://github.com/yurikleb/libuvc`
5. Install OpenCV 4: Try Method 1 (pip install) from [this tutorial](https://www.pyimagesearch.com/2019/09/16/install-opencv-4-on-raspberry-pi-4-and-raspbian-buster/).  
Basically you only need the dependencies from step #2 and then install openCV via this command:  
`pip3 install opencv-contrib-python==4.1.0.25`

7. Check [SPI](https://learn.sparkfun.com/tutorials/raspberry-pi-spi-and-i2c-tutorial/all#spi-on-pi) and [I2C](https://learn.sparkfun.com/tutorials/raspberry-pi-spi-and-i2c-tutorial/all#i2c-on-pi) are enabled  
**IMPORTANT:** Protoneer CNC Shield - the SDA and SCL pins of the I2C/GROVE connector are flipped. Make sure to cross solder the cables connected to those pins. more info [here](https://github.com/dlx-designlab/Attune/blob/Python_CV_Tests/img/cnc-board-i2c.jpg) and [here](https://forum.protoneer.co.nz/viewtopic.php?f=22&t=7656).
8. Attach a G-Scope to the Pi
12. In Pi Preferences > Raspberry Pi Configuration:  
    - Change Pi boot settings to "Boot to CLI"

13. [Configure the Pi as an Access Point](https://www.raspberrypi.org/documentation/configuration/wireless/access-point-routed.md) (skip the "Enable routing and IP masquerading" step)  
When configuring the "hostapd.conf" file use the settings below.  
**IMPORTANT**: Update `scoPi_YourGScope##` with the real number of the G-Scope attached to the Pi. e.g. `ssid=scoPi_04` and check the `country_code` is correct:  
    ```
    country_code=JP
    interface=wlan0 
    driver=nl80211
    ssid=scoPi_YourGscope##
    hw_mode=g
    channel=7
    wmm_enabled=0
    macaddr_acl=0
    auth_algs=1
    ignore_broadcast_ssid=0
    ```



# Updating
 
In order to update the Scope-Control app to the latest version you will need to:
1. Disable the "scoPi_##" hotspot
2. Connect the Pi to your home/work wifi network which has access to the internet
3. Download the update from this Github repo
4. Re-enable the  #scoPi_##" hotspot
  
### Please follow the instructions below:
  
1. Turn on the scope and connect to the "scoPi_##" hotspot

2. Connect to the Pi via SSH:
    * **On MacOS/Linux** open terminal and type: `ssh pi@raspberrypi.local`
    * **On Windows** use [PuTTY](https://www.putty.org/) and open a new SSH connection to: "raspberrypi.local"  
You might need to install [Bonjour](https://support.apple.com/kb/DL999?locale=en_US) to be able to connect to "hostname.local" address instead of an IP address  
![putty-screenshot](https://github.com/dlx-designlab/Attune/blob/master/putty-screenshot.jpg)

    If it's the 1st time you are connecting to this Pi, type in: 'yes'  
    Input username (Windows only): pi  
    Input password: attune2020  
    If successful, your command line should say: `pi@raspberrypi:~ $`

3. Turn off the scope-control app: `sudo supervisorctl stop scope_app`

4. Configure your WiFi settings (skip this step if you configured this before):  
    `sudo nano /etc/wpa_supplicant/wpa_supplicant.conf`  
  
    Go to the bottom of the file and add the following:  
    ```
    network={
        ssid="testing"
        psk="testingPassword"
    }
    ```  
    Update the `ssid` and the `psk` values to match your WiFi network Name and Password  
    Press CTL + X to save and close the file  
    Press 'Y' to confirm saving changes

5. Disable the "scopi_##" Network:  
`sudo nano /etc/dhcpcd.conf `  
  
    Go to the bottom of the file and comment the last 3 lines (add '#' before each line) so it looks like this:
    ```
    #interface wlan0
    #    static ip_address=192.168.4.1/24
    #    nohook wpa_supplicant
    ```  
    Press CTL + X to save and close the file  
    Press 'Y' to confirm saving changes

6. Reboot the pi (the SSH connection to the pi will close):  
`sudo reboot now`

7. The Pi Should reboot and connect to your local WiFi network configured in step 4

8. Connect your computer to the same local WiFi network and SSH into the Pi gain (as described in step 2)

9. Turn off the scope-control app:  
`sudo supervisorctl stop scope_app`

10. Goto the App Directory:  
`cd Projects/Attune/`

11. Get the latest version of the app from Github:  
`git pull`  
Input your Github username and password.  
If successful, you should see the list of the updated files (something similar to this):  
![git pull screenshot](https://github.com/dlx-designlab/Attune/blob/Python_CV_Tests/img/git-update-screenshot.png)

12. Activate the "scopi_##" Network:  
`sudo nano /etc/dhcpcd.conf `  
Go to the bottom of the file and un-comment the last 3 lines, (remove '#' before each line) so it looks like this:  
    ```
    interface wlan0
        static ip_address=192.168.4.1/24
        nohook wpa_supplicant
    ```  
    Press CTL + X to save and close the file   
    Press 'Y' to confirm saving changes

13. Reboot the pi (the SSH connection to the pi will close):  
`sudo reboot now`

14. Wait for the Pi to reboot.  
Connect to the "scopi_##" network from your laptop or phone.  
Check the app works and the new features are available!


error log:
 ```
[ WARN:0] global /home/nvidia/host/build_opencv/nv_opencv/modules/videoio/src/cap_gstreamer.cpp (933) open OpenCV | GStreamer warning: Cannot query video position: status=0, value=-1, duration=-1
Traceback (most recent call last):
  File "/home/attune/Projects/tensorrt_demos/utils/yolo_with_plugins.py", line 256, in __init__
    allocate_buffers(self.engine)
  File "/home/attune/Projects/tensorrt_demos/utils/yolo_with_plugins.py", line 153, in allocate_buffers
    stream = cuda.Stream()
AttributeError: module 'pycuda.driver' has no attribute 'Stream'

The above exception was the direct cause of the following exception:

Traceback (most recent call last):
  File "trt_yolo.py", line 116, in <module>
    main()
  File "trt_yolo.py", line 103, in main
    trt_yolo = TrtYOLO(args.model, (h, w), args.category_num)
  File "/home/attune/Projects/tensorrt_demos/utils/yolo_with_plugins.py", line 258, in __init__
    raise RuntimeError('fail to allocate CUDA resources') from e
RuntimeError: fail to allocate CUDA resources
^CException ignored in: <module 'threading' from '/usr/lib/python3.6/threading.py'>
Traceback (most recent call last):
  File "/usr/lib/python3.6/threading.py", line 1294, in _shutdown
    t.join()
  File "/usr/lib/python3.6/threading.py", line 1056, in join
    self._wait_for_tstate_lock()
  File "/usr/lib/python3.6/threading.py", line 1072, in _wait_for_tstate_lock
    elif lock.acquire(block, timeout):
KeyboardInterrupt
Exception ignored in: <bound method TrtYOLO.__del__ of <utils.yolo_with_plugins.TrtYOLO object at 0x7f7dc67a90>>
Traceback (most recent call last):
  File "/home/attune/Projects/tensorrt_demos/utils/yolo_with_plugins.py", line 265, in __del__
    del self.outputs
AttributeError: outputs
^C^C
attune@attune-jetson:~/Projects/tensorrt_demos$ ^C
attune@attune-jetson:~/Projects/tensorrt_demos$ sudo python3 trt_ssd_async.py --usb 0 --model ssd_mobilenet_v1_coco
[sudo] password for attune: 
[ WARN:0] global /home/nvidia/host/build_opencv/nv_opencv/modules/videoio/src/cap_gstreamer.cpp (933) open OpenCV | GStreamer warning: Cannot query video position: status=0, value=-1, duration=-1
Traceback (most recent call last):
  File "trt_ssd_async.py", line 185, in <module>
    main()
  File "trt_ssd_async.py", line 166, in main
    cuda.init()  # init pycuda driver
AttributeError: module 'pycuda.driver' has no attribute 'init'
^CException ignored in: <module 'threading' from '/usr/lib/python3.6/threading.py'>
Traceback (most recent call last):
  File "/usr/lib/python3.6/threading.py", line 1294, in _shutdown
    t.join()
  File "/usr/lib/python3.6/threading.py", line 1056, in join
    self._wait_for_tstate_lock()
  File "/usr/lib/python3.6/threading.py", line 1072, in _wait_for_tstate_lock
    elif lock.acquire(block, timeout):
KeyboardInterrupt
FATAL: exception not rethrown
^C^CAborted
attune@attune-jetson:~/Projects/tensorrt_demos$ 
```