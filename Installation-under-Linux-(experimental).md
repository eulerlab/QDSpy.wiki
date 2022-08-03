hostname `raspberrypi`  
user `qdspy`  
password `Rabbit`  

SSH and I2C enabled; bluetooth off

if a warning appears (` WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!`) then remove all
keys belonging to that host
```
ssh-keygen -R raspberrypi
```

```
python3 -m venv qdspy
source qdspy/bin/activate

pip install --upgrade pip
git clone -b experimental https://github.com/eulerlab/QDSpy.git

sudo apt-get install libatlas-base-dev
pip install --upgrade numpy

sudo apt-get install mesa-utils

sudo apt install libhidapi-hidraw0
sudo apt install libhidapi-libusb0
pip install hidapi hid

pip install pyglet==1.4.10
pip install moviepy psutil pyserial
pip install pyopengl
```

```
sudo nano ~/.bashrc
```
Add:
```
PATH="${PATH}:/home/qdspy/QDSpy"
export PATH
PYTHONPATH="${PYTHONPATH}:/home/qdspy/QDSpy"
export PYTHONPATH
```
Reboot.


-----





If running Raspberry Pi OS (standard Linux) on a RPi, use `pip3`.

`hidapi` (e.g. Ubuntu):
```
sudo apt-get install python-dev libusb-1.0-0-dev libudev-dev
sudo pip install --upgrade setuptools
sudo pip install hidapi
```
Download the respective wheel file from [pypi.org](https://pypi.org/project/hidapi/#files) and extract it into `.../QDSpy/Devices`.

`hidapi` (Raspberry Pi OS):
```
sudo apt install libhidapi-hidraw0
sudo apt install libhidapi-libusb0
sudo pip3 install hidapi hid
```
pip3 install --ugrade numpy

Other requirements:
```
pip install pyglet==1.4.10
sudo apt-get install python-opengl
pip install pyopengl
sudo pip install moviepy psutil pyserial numpy
```
Qt GUI:
```
sudo pip install pyqt5
```
Troubleshooting: if: "qt.qpa.plugin: Could not load the Qt platform plugin "xcb" in "" even though it was found." try
```
sudo apt install libxcb-xinerama0
```