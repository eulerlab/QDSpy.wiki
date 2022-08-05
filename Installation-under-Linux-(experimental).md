- [Installation on a Raspberry Pi 4]()
- [Current issues](https://github.com/eulerlab/QDSpy/wiki/Installation-under-Linux-(experimental)#current-issues)
- [Github notes (a reminder to myself ...)]()

### Installation on a Raspberry Pi 4

The following procedure was tested on a Raspberry Pi 4 (4 GB) running 32-bit Raspbian (bullseye).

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

```
export DISPLAY=:0
...
```

### Current issues

- use of shaders unclear
- `SwapIntervalEXT()` not supported?
- so far no GUI

### Contributing via github

https://github.com/cli/cli/blob/trunk/docs/install_linux.md

```
git config --global user.name "teuler"
git config --global user.email "thomas.euler@cin.uni-tuebingen.de"
git add .
git commit -m "Make RPi compatible"
```
If needed:
```
gh auth login
```
Then finally:
``` 
git push origin experimental
``` 
