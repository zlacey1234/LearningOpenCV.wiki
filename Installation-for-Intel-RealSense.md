
## Installing Realsense software

### Realsense SDK
- Open a terminal window in Odroid and execute the following commands in order.
```
cd ~
git clone https://github.com/IntelRealSense/librealsense.git
sudo apt-get install git libssl-dev libusb-1.0-0-dev pkg-config libgtk-3-dev
sudo apt-get install libglfw3-dev
cd librealsense
./scripts/setup_udev_rules.sh
```
ODROID ONLY
```
./scripts/patch-realsense-ubuntu-odroid-xu4-4.14.sh
```
LAPTOP ONLY (Ubuntu 14/16/18 with LTS kernel) 
```
./scripts/patch-realsense-ubuntu-lts.sh
```
```
mkdir build
cd build
cmake ../ -DBUILD_EXAMPLES=true -DBUILD_GRAPHICAL_EXAMPLES=false
sudo make uninstall && make clean && make && sudo make install
```
### Realsense-ROS
- *ddynamic_reconfigure* (dependency) (may be optional. directly try realsense-ros first)
```
cd ~/catkin_ws/src
git clone https://github.com/pal-robotics/ddynamic_reconfigure.git
cd ..
catkin_make
echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc
source ~/.bashrc
```
- realsense ros
```
cd ~/catkin_ws/src
git clone https://github.com/IntelRealSense/realsense-ros.git
cd realsense-ros/
git checkout `git tag | sort -V | grep -P "^\d+\.\d+\.\d+" | tail -1`
cd ..
catkin_init_workspace
cd ..
catkin_make clean
catkin_make -DCATKIN_ENABLE_TESTING=False -DCMAKE_BUILD_TYPE=Release
catkin_make install
echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc
source ~/.bashrc
```