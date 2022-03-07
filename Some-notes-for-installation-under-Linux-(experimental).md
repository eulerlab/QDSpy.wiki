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