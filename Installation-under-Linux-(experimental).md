- [Installation on a Raspberry Pi 4]()
- [Current issues](https://github.com/eulerlab/QDSpy/wiki/Installation-under-Linux-(experimental)#current-issues)
- [Github notes](https://github.com/eulerlab/QDSpy/wiki/Installation-under-Linux-(experimental)#github-notes)

### Installation on a Raspberry Pi 4

The following procedure was tested on a Raspberry Pi 4 (4 GB) running 32-bit Raspbian (bullseye). It is assumed that:

- the hostname is `raspberrypi`, 
- with a user `qdspy` and the password being `Rabbit`. 
- SSH and I2C must be enabled; bluetooth should be off if not needed.
- The system is up to date (`sudo apt-get update`, `sudo apt-get upgrade`).

> Hint: _When remote-connecting via SSH and if a warning appears (` WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!`), then remove all keys belonging to that host with `ssh-keygen -R raspberrypi`._

1. Start by creating a new Python environment in the `home` directory and activate the enviromnent:

    ```
    cd ~
    python3 -m venv qdspy
    source qdspy/bin/activate
    ```
2. Make sure that `pip` is up to date and clone the experimental branch of QDSpy:

    ```
    pip install --upgrade pip
    git clone -b experimental https://github.com/eulerlab/QDSpy.git
    ```

3. Install required packages:
    
    ``` 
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

4. Make sure that the QDSpy directory is known to the system by editing `.bashrc`:

    ```
    sudo nano ~/.bashrc
    ```
    Add the following lines at the end:
    ```
    PATH="${PATH}:/home/qdspy/QDSpy"
    export PATH
    PYTHONPATH="${PYTHONPATH}:/home/qdspy/QDSpy"
    export PYTHONPATH
    ```
    ... and reboot.

5. Test the installation

    After the reboot, re-activate the Python environment and change into the `QDSpy` folder: 
    ```
    source qdspy/bin/activate
    cd QDSpy
    ```
    If you are in a remote SSH shell, make sure that a display for the QDSpy stimulus window is known:
    ```
    export DISPLAY=:0
    ````
    Start a test stimulus:
    ``` 
    python Stimulus/RGC_BWNoise_2.py
    ```

### Current issues

- use of shaders unclear
- `SwapIntervalEXT()` not supported?
- so far no GUI

### DLDCR2030 ...

- Make sure that the correct I2C port is selected. Check in `/dev/` for port number (e.g. indicated by a folder `dev/i2c-22`) and change in `i2c.py` provided with the TI tools accordingly.



### GitHub notes (a reminder to myself ...)

If the repository was cloned using HTTPS, it is recommended to use GitHub CLI for managing credentials. To install `gh`, go [here](https://github.com/cli/cli/blob/trunk/docs/install_linux.md). Then authenticate to Git using `gh auth login` and follow the instructions.

To contribute changes:
```
git config --global user.name "user_name"
git config --global user.email "email_address"
git add .
git commit -m "what has changed"
git push origin experimental
``` 
