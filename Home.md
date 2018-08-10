## Welcome to the OpenCV-for-arm wiki!

### Instructions for cross-compiling the latest / any version of OpenCV from source for ARM Linux targets

#### Few notes before getting started:
  * Cross-compiling is faster compared to compiling natively on the target platform but requires some additional steps that may seem tricky if you are new to Linux.
  * Double check the CMAKE configuration you use to build OpenCV to make sure it is suitable as well as can leverage all the hardware capabilities available on the target ARM hardware.
    * For example,
      * If the target is a multi-core ARM SoC, you can enable TBB using: `-DWITH_TBB=ON -DBUILD_TBB=ON`
      * If the target has a Vector Floating Point (VFP) unit, you can enable the VFP hardware acceleration using: `-DENABLE_VFPV3=ON`
      * If the target supports NEON SIM, you can enable the NEON intrinsics for acceleration using: `-DENABLE_NEON=ON` 

#### Steps to cross compile OpenCV for ARM Linux targets
[Adapted from gist:]

1. Install pre-requisite tools and libraries on the host and the target machines:

* 1.1 On the Host machine:
  Run the following commands:

  `sudo apt-get update && sudo apt-get upgrade`

  `sudo apt-get install build-essential cmake pkg-config libjpeg-dev libtiff5-dev libjasper-dev libpng12-dev libavcodec-dev libavformat-dev libswscale-dev libv4l-dev libxvidcore-dev libx264-dev libgtk2.0-dev libgtk-3-dev libcanberra-gtk* libatlas-base-dev gfortran python2.7-dev python3-dev crossbuild-essential-armhf gawk pkg-config git pkg-config-arm-linux-gnueabihf sshfs`

*  1.2 On the Target (ARM) machine: 
  Run the following commands:

    `sudo apt-get install ffmpeg libpng-dev`

    `sudo pip install numpy`

    `sudo pip3 install numpy`

2. Mount the root file system of the target locally on the host system to make the `make` and `make install` install all the required dependencies appropriately

   `mkdir ~/targetsysroot`

   `sudo sshfs <target_username>@<ip_of_target>:/ ~/targetsysroot/ -o transform_symlinks -o allow_other`

   `sudo ln -s /home/{your_username}/targetsysroot/usr/lib/arm-linux-gnueabihf/ /usr/lib/arm-linux-gnueabihf`

   `sudo ln -s /home/{your_username}/targetsysroot/lib/arm-linux-gnueabihf/ /lib/arm-linux-gnueabihf`

   `sudo ln -s /home/{your_username}/taargetsysroot/usr/share /usr/share/arm-linux-gnueabihf`

   `sudo ln -s /home/{your_username}/targetsysroot/usr/include/arm-linux-gnueabihf /usr/include/arm-linux-gnueabihf`

   `export PKG_CONFIG_SYSROOT_DIR=/home/{your_username}/targetsysroot`

   `export PKG_CONFIG_PATH=/usr/share/arm-linux-gnueabihf/pkgconfig:/home/{your_username}/targetsysroot/usr/lib/pkgconfig`

   `arm-linux-gnueabihf-pkg-config --libs gtk+-2.0`

   `arm-linux-gnueabihf-pkg-config --cflags gtk+-2.0`
     
3. Checkout the OpenCV source and prepare the build on the Host machine

   `cd ~/`

   `mkdir opencvcv_armhf && opencv_armhf`

   `wget -O opencv.zip https://github.com/opencv/opencv/archive/<OPENCV_VERSION>.zip`

    Example for OpenCV version 3.4:
   `wget -O opencv.zip https://github.com/opencv/opencv/archive/3.4.2.zip`

   `unzip opencv.zip`

   `wget -O opencv_contrib.zip https://github.com/opencv/opencv_contrib/archive/3.4.2.zip`

   `unzip opencv_contrib.zip`

   `cd opencv-3.4.2`

   `mkdir build && cd build`

   `nano ../platforms/linux/arm-gnueabi.toolchain.cmake`
   Add the following to the start of the file:

   ```cmake
   set(ENV{PKG_CONFIG_PATH} "/usr/share/arm-linux- 
   gnueabihf/pkgconfig:/home/{your_username}/mntsysroot/usr/lib/pkgconfig")
   set(ENV{PKG_CONFIG_SYSROOT_DIR} "/home/{your_username}/mntsysroot")
   set(PKG_CONFIG_EXECUTABLE "/usr/bin/arm-linux-gnueabihf-pkg-config")
   set(ENV{LD_LIBRARY_PATH} "/home/{your_username}/mntsysroot/usr/lib")
   set(ENV{C_INCLUDE_PATH} "/home/{your_username}/mntsysroot/usr/include")
   set(ENV{CPLUS_INCLUDE_PATH} "/home/{your_username}/mntsysroot/usr/include")
   ```
   save and exit
   Then run

   `cmake -D CMAKE_BUILD_TYPE=RELEASE -D OPENCV_EXTRA_MODULES_PATH=~/ocv_armhf/opencv_contrib-3.3.0/modules -D ENABLE_NEON=ON -D ENABLE_VFPV3=ON -D BUILD_TESTS=OFF -D INSTALL_PYTHON_EXAMPLES=OFF -D BUILD_EXAMPLES=OFF -D CMAKE_TOOLCHAIN_FILE=../platforms/linux/arm-gnueabi.toolchain.cmake -D WITH_TBB=ON -D BUILD_TBB=ON  ..`

   If everything goes well, this will generate the Makefile. Check the messages to make sure that python 2.7 and 3.5 both have Libraries and numpy_include dirs set and none of them are showing NO.
   Then run: 
   `make -j8`

   after its complete, run make install and it will put the binaries inside install folder inside the build directory. 
   Compress the install directory by running `tar -zcvf opencv_build3.4.2.tar.gz install`.
 
 4.Copy the tar.gz file to "target machine". run `tar -xf opencv_build3.4.2.tar.gz`.

   `run sudo rsync -a install/ /usr/local`

   `sudo ldconfig -v`

   then cd into /usr/local/lib/python3.5/dist-packages

   run `sudo ln -s cv2.cpython-35m-x86_64-linux-gnu.so cv2.so`
  
 5. Done! Try running python2 and python3 and check if import cv2 happens without any error.
