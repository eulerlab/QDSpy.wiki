- [Installation on a Raspberry Pi 4B](https://github.com/eulerlab/QDSpy/wiki/Installation-under-Linux-(experimental)#Installation-on-a-Raspberry-Pi-4B)
- [Current issues](https://github.com/eulerlab/QDSpy/wiki/Installation-under-Linux-(experimental)#current-issues)
- [Notes](https://github.com/eulerlab/QDSpy/wiki/Installation-under-Linux-(experimental)#notes)

## Installation on a Raspberry Pi 4B

The following procedure was tested on a Raspberry Pi 4B (4 GB) running 64-bit Raspbian (bookworm). It is currently being adapted to a Raspberry Pi 5, therefore, these instructions may change in the future. For the installation, we assume that:

- the hostname is `rpi5qdspy`, 
- with a user `qdspy` and the password being `Rabbit`. 
- SSH and I2C must be enabled; bluetooth should be off if not needed.
- The system is up to date (`sudo apt-get update`, `sudo apt-get upgrade`).

> NOTE: _When remote-connecting via SSH and if a warning appears (` WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!`), then remove all keys belonging to that host with `ssh-keygen -R raspberrypi`._

1. Start by creating a new Python environment in the `home` directory and activate the environment:

    ```
    cd ~
    python -m venv qdspy
    source qdspy/bin/activate
    ```
2. Make sure that `pip` is up to date and clone the experimental branch of QDSpy:

    ```
    pip install --upgrade pip
    git clone -b experimental https://github.com/eulerlab/QDSpy.git
    ```

3. Install required packages:
    
    ``` 
    sudo apt install python3-pyqt6
    sudo apt-get install libatlas-base-dev
    pip install --upgrade numpy
    sudo apt-get install mesa-utils
    sudo apt install libhidapi-hidraw0
    sudo apt install libhidapi-libusb0
    pip install hidapi hid
    pip install pyglet==1.5.29
    pip install "moviepy<2.0" 
    pip install psutil pyserial
    pip install pyopengl
    pip install pygame
    pip install lgpio
    pip install gpiozero
    pip install colorama
    pip install paho-mqtt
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
    export DISPLAY=:0
    ```
    ... and reboot.

5. Test the installation

    After the reboot, re-activate the Python environment and change into the `QDSpy` folder: 
    ```
    source qdspy/bin/activate
    cd QDSpy
    export DISPLAY=:0
    ```
    The `export DISPLAY=:0` is only needed if you are in a remote SSH shell and if the command is not already included in the `.bashrc` file (see above).  
    Start a test stimulus:
    ``` 
    python Stimuli/noise_Colored1.py
    ```

6. Change some settings from the default in the `QDSpy.ini` file, which has been created by running the first stimulus. 
   To direct the stimulus window as fullscreen to display #0, change in section `[Stage]`:
   ```
   int_screen_width_pix = 0
   int_screen_index = 0
   ```
   To enable the use of movies (which are treated as textures), change in section `[Tweaking]`:
   ```
   bool_use3dtextures = 1
   ```

7. To display a grating on the desktop and remove the trash bin symbol, open the desktop configuration file:
   ```
   sudo nano /etc/xdg/pcmanfm/LXDE-pi/desktop-items-0.conf
   ```
   ... and change the following lines:
   ```
   wallpaper_mode=stretch
   wallpaper=/home/qdspy/QDSpy/grating.jpg
   show_trash=0
   ```

## Current issues
For a detailed list of open and solved issues, see [release notes](https://github.com/eulerlab/QDSpy/wiki/Release-notes).

- `SwapIntervalEXT()` not supported? Dropped frames like due to non-vsynched graphics.
- No GUI under Linux

## Notes

### Use remote SFTP to work on the RPi from Visual Studio Code

1. Ìnstructions on the RPi side were based on [this](https://pimylifeup.com/raspberry-pi-ftp/):
   ```
   sudo apt install vsftpd
   sudo nano /etc/vsftpd.conf
   ```
   Change the configuration settings to:
   ```
   anonymous_enable=NO
   local_enable=YES
   write_enable=YES
   local_umask=022
   chroot_local_user=YES
   user_sub_token=$USER
   local_root=/home/$USER
   ```

2. Start FTP server with:
   ```
   sudo service vsftpd restart
   ```

3. In Visual Studio Code, install the `Remote FS` extension and add the following configuration. Make sure that you use the IP address of your RPi and change `"username"` and `"rootPath"` if your installation is different from what is described above.
   ```
   "remotefs.remote": {
      "dev": {
      "scheme": "sftp",
      "host": "172.20.10.2",
      "username": "qdspy",
      "rootPath": "/home/qdspy/QDSpy"
      }
   }
   ```

### GitHub

If the repository was cloned using HTTPS, it is recommended to use GitHub CLI for managing credentials. To install `gh`, go [here](https://github.com/cli/cli/blob/trunk/docs/install_linux.md). Then authenticate to Git using `gh auth login` and follow the instructions.

To contribute changes:
```
git config --global user.name "user_name"
git config --global user.email "email_address"
git add .
git commit -m "what has changed"
git push origin experimental
``` 


