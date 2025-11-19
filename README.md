# Instructions for OpenVINS + Nvidia Jetson Orin Nano + Intel Realsense d455 setup

## Step 1: Install ROS

For this project we have decided to use ROS2 Humble you can refer to the following link on how to install and test ROS2 on a Jetson:
https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html

- Set locale:
```sh
locale  # check for UTF-8

sudo apt update && sudo apt install locales
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8

locale  # verify settings
```sh

- Setup Sources:

```sh
sudo apt install software-properties-common
sudo add-apt-repository universe

sudo apt update && sudo apt install curl -y
export ROS_APT_SOURCE_VERSION=$(curl -s https://api.github.com/repos/ros-infrastructure/ros-apt-source/releases/latest | grep -F "tag_name" | awk -F\" '{print $4}')
curl -L -o /tmp/ros2-apt-source.deb "https://github.com/ros-infrastructure/ros-apt-source/releases/download/${ROS_APT_SOURCE_VERSION}/ros2-apt-source_${ROS_APT_SOURCE_VERSION}.$(. /etc/os-release && echo ${UBUNTU_CODENAME:-${VERSION_CODENAME}})_all.deb"
sudo dpkg -i /tmp/ros2-apt-source.deb
```

- Install ROS2:
```sh
sudo apt update
sudo apt upgrade
sudo apt install ros-humble-desktop
```

- Test:
```sh
source /opt/ros/humble/setup.bash
ros2 run demo_nodes_cpp talker # run this in one terminal 
```

```sh
source /opt/ros/humble/setup.bash
ros2 run demo_nodes_py listener # run this in another terminal
```

## Step 2: Install librealsense(from source)

The way that we have found to make the d455 work properly with the Jetson was by using the user space USB backend, which involves buiild the librealsense from source. I may lead to FPS drop but is better than working with kernel patches.  

- Install dependencies:
```sh
sudo apt-get update && sudo apt-get upgrade && sudo apt-get dist-upgrade
sudo apt-get install libssl-dev libusb-1.0-0-dev libudev-dev pkg-config libgtk-3-dev
sudo apt-get install git wget cmake build-essential
sudo apt-get install libglfw3-dev libgl1-mesa-dev libglu1-mesa-dev at
```

- Clone the Realsense Repo:
```sh
cd ~
git clone https://github.com/IntelRealSense/librealsense.git
```

- Build and Install:
```sh
cd librealsense
mkdir build && cd build

# configure: RSUSB backend, no kernel patching
cmake .. -DFORCE_RSUSB_BACKEND=ON -DCMAKE_BUILD_TYPE=Release

make -j$(nproc)
sudo make install
```
- Test:
```sh
realsense-viewer # Display application should open
rs-enumarate-devices # Show connect realsense devices and respective settings

lsusb # In case the above don't work test this to see if the device is being detected by the system
```
