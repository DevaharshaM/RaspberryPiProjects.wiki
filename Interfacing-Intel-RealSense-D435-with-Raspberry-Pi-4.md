* I am using Raspberry Pi 4 Model B.
* Raspberry Pi is booted using 64-bit Bookworm OS. It comes with Python 3.11 as default python version. 

# Pre-install Requirements

Start with updating, upgrading, and installing dependencies and tools:

```sh
sudo apt-get update && sudo apt-get dist-upgrade
sudo apt-get install automake libtool vim cmake libusb-1.0-0-dev libx11-dev xorg-dev libglu1-mesa-dev
```

Expand the filesystem by selecting the Advanced Options menu entry, and select yes to rebooting:

```sh
sudo raspi-config
```

Increase swap to 2GB by changing the file below to CONF_SWAPSIZE=2048:

```sh
sudo vi /etc/dphys-swapfile
```

Apply the change:

```sh
sudo /etc/init.d/dphys-swapfile restart swapon -s
```

Create a new udev rule:

```sh
cd ~
git clone https://github.com/IntelRealSense/librealsense.git
cd librealsense
sudo cp config/99-realsense-libusb.rules /etc/udev/rules.d/
```

Apply the change (needs to be run by root):

```sh
sudo su
udevadm control --reload-rules && udevadm trigger
exit
```

Modify the path by adding the following line to the .bashrc file:

```sh
echo 'export LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH' >> ~/.bashrc
```

Apply the change:

```sh
source ~/.bashrc
```

# Installation

Install protobuf — Google's language-neutral, platform-neutral, extensible mechanism for serializing structured data:

```sh
cd ~
git clone --depth=1 -b v3.10.0 https://github.com/google/protobuf.git
cd protobuf
./autogen.sh
./configure
make -j1
sudo make install
cd python
export LD_LIBRARY_PATH=../src/.libs
python3 setup.py build --cpp_implementation
python3 setup.py test --cpp_implementation
sudo python3 setup.py install --cpp_implementation
export PROTOCOL_BUFFERS_PYTHON_IMPLEMENTATION=cpp
export PROTOCOL_BUFFERS_PYTHON_IMPLEMENTATION_VERSION=3
sudo ldconfig
protoc --version
```

Install libtbb-dev parallelism library for C++:

```sh
cd ~
wget https://github.com/PINTO0309/TBBonARMv7/raw/master/libtbb-dev_2018U2_armhf.deb
sudo dpkg -i ~/libtbb-dev_2018U2_armhf.deb
sudo ldconfig
rm libtbb-dev_2018U2_armhf.deb
```

Install RealSense SDK librealsense:

```sh
cd ~/librealsense
mkdir build && cd build
cmake .. -DBUILD_EXAMPLES=true -DCMAKE_BUILD_TYPE=Release -DFORCE_LIBUVC=true
make -j1
sudo make install
```

Install RealSense SDK pyrealsense2 Python bindings for librealsense:

```sh
cd ~/librealsense/build
cmake .. -DBUILD_PYTHON_BINDINGS=bool:true -DPYTHON_EXECUTABLE=$(which python3)
make -j1
sudo make install
```

Modify the path by adding the following line to the .bashrc file:

```sh
echo 'export PYTHONPATH=$PYTHONPATH:/usr/local/lib' >> ~/.bashrc
```

Apply the change:

```sh
source ~/.bashrc
```

Install OpenGL:

```sh
pip install PyOpenGL PyOpenGL_accelerate
```

Change Pi settings (enable OpenGL):

```sh
sudo raspi-config
# "7. Advanced Options" – "A8 GL Driver" – "G2 GL (Fake KMS)" (optional)
```

VNC into the Raspberry Pi and run the built-in viewer from a terminal window:

```sh
realsense-viewer
```
