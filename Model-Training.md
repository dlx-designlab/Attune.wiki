# Tagging images
How to tag

# Cropping and Exporting tagged images
Howto prepare tagged images for training in roboflow

# Roboflow
Import to roboflow and train in colab

# Convert to TensorTR
At the end of the previous step, you should have 2 files: .cfg and .weights  
You can also download the latest version from [here](https://drive.google.com/drive/u/1/folders/136dqbZByFWj8gAgZn6YKGu23IRrQTnVt)
You will need to convert them to an ONNX and then to TRT format on the machine that will be running the detection software.

## Install dependencies required for YOLOv4 

1. Install dependencies required for YOLOv4 (based on [this post](https://jkjung-avt.github.io/setting-up-xavier-nx/)):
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

2. Make sure the G-Scope is connected and working (follow steps 7-10 [here](https://github.com/dlx-designlab/Attune/wiki/Nvidia-Jetson-Guide#fresh-install-step-by-step))

3. Download 