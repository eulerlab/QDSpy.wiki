- [Installation on a Raspberry Pi 4B]()
- [Using QDSpy to display stimuli on a TI DLP® LightCrafter™ Display 230NP](https://github.com/eulerlab/QDSpy/wiki/Installation-under-Linux-(experimental)#using-qdspy-to-display-stimuli-on-a-ti-dlp-lightcrafter-display-230np)
- [Current issues](https://github.com/eulerlab/QDSpy/wiki/Installation-under-Linux-(experimental)#current-issues)
- [Notes to myself](https://github.com/eulerlab/QDSpy/wiki/Installation-under-Linux-(experimental)#notes-to-myself)

### Installation on a Raspberry Pi 4B

The following procedure was tested on a Raspberry Pi 4B (4 GB) running 64-bit Raspbian (bullseye). It is currently being adapted to a Raspberry Pi 5 running 64-bit Raspbian (bookworm), therefore, these instructions may change.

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
    sudo apt-get install libatlas-base-dev
    pip install --upgrade numpy
    sudo apt-get install mesa-utils
    sudo apt install libhidapi-hidraw0
    sudo apt install libhidapi-libusb0
    pip install hidapi hid
    pip install pyglet==1.5.29
    pip install moviepy psutil pyserial
    pip install pyopengl
    pip install pygame
    pip install lgpio
    pip install gpiozero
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
    python Stimuli/noise_colored1.py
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

### Using QDSpy to display stimuli on a [TI DLP® LightCrafter™ Display 230NP](https://www.ti.com/tool/DLPDLCR230NPEVM)

A video of a test using a remote SSH shell (from a Windows PC) is available [here](https://www.youtube.com/watch?v=UVDrtV2O6U0).

> DISCLAIMER: _These instructions are provided as-is. Improper use of the software may damage LCr and/or the Raspberry Pi and the user takes full responsibility for any damages._

> NOTE: _Other than described in the manual, the LCr seems to need more that 5 V; in my hands 5.5 V were needed to run it reliable (keep it from rebooting)._

1. Use the provided ribbon cable to set up the connection between the LCr and the RPi 4 as described in the LCr's manual ([dlpu103a.pdf](https://www.ti.com/lit/pdf/dlpu103)).

2. Modify `boot/config.txt` (or `boot/firmware/config.txt` for later OS versions) according to the LCr manual; a tested configuration file is also available [here](https://github.com/eulerlab/QDSpy/blob/experimental/Devices/dldcr230/config.txt). 

3. Make sure that the correct I2C port is selected in [`i2c.py`](https://github.com/eulerlab/QDSpy/blob/experimental/Devices/dldcr230/i2c.py]. Check in `/dev/` for port number (e.g. indicated by a folder `dev/i2c-11`) and change `i2c.py` accordingly. You may need to try the available I2C ports to find the one the projector is connected to.

4. Configure LCr for parallel mode, basically making it a display that the Raspberry Pi can use.
    ```
    source qdspy/bin/activate
    cd ~/QDSpy
    export DISPLAY=:0
    python Devices/dldcr230/init_parallel_mode.py
    ```
    Now the Desktop should be visible.
    (__This is where it currently fails with the RPi 5 ...__)

4. Run a stimulus
    ```
    python Stimuli/noise_colored1.py
    ``` 

### Trouble-shooting

- If the projector continues to reboot, make sure that the power supply provides at least 4 A (as given in the manual). Also, it may help to increase the supply voltage to 5.5 V (do at your own risk!).

### Current issues

- Use of shaders unclear ...
- `SwapIntervalEXT()` not supported? Dropped frames like due to non-vsynched graphics.
- So far no GUI

## Notes to myself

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

### DPI timing with the DLP230NP EVM

#### Raspberry Pi configuration (`/boot/config.txt`) for bullseye

```
hdmi_force_hotplug=1
hdmi_group=2
hdmi_mode=82
config_hdmi_boost=4

# Configure I2C on GPIO Pins #22 and #23
dtoverlay=i2c-gpio,i2c-gpio_sda=23,i2c_gpio_scl=22,i2c_gpio_delay_us=2

# Configure DPI on GPIO Pins #0 through #21
gpio=0=op
gpio=0=pn
gpio=1-27=ip
gpio=1-27=pn

# Enable DPI18 Overlay
enable_dpi_lcd=1
display_default_lcd=1
dpi_group=2
dpi_mode=87

# Configure DPI Video Timings
# RGB 666 CFG 1 (MODE 5)
dpi_output_format=458773 

# 58 Hz Timings (Low-End Spec)
# Works at GPIO DRIVE 5-7
hdmi_timings=1920 0 20 10 10 1080 0 10 10 10 0 0 0 58 0 125000000 3
```

#### Raspberry Pi configuration (`/boot/config.txt`) for bookworm

Currently not working. The DLP is not recognized / fully configured as a display. Possible reasons:
- TI recommends increasing the driving current of the pins; not easily done in bookwork (at least, from what I saw)
- Two option(`output enable disable`, `output enable mode` used to configure the DLP are not supported by the KVM driver (for details, see [here](https://pip.raspberrypi.com/categories/685-whitepapers-app-notes/documents/RP-003471-WP/Using-a-DPI-display.pdf).

Translation of bullseye parameters to bookworm so far:
```
hdmi_timings=    
[h_active_pixels] 1920 -> hactive, Horizontal active pixels  
[h_sync_polarity] 0 -> hsync-invert, Horizontal sync active low  
[h_front_porch] 20 -> hfp, Horizontal front porch  
[h_sync_pulse] 10 -> hsync, Horizontal sync pulse width  
[h_back_porch] 10 -> hbp, Horizontal back porch    
[v_active_lines] 1080 -> vactive, Vertical active lines  
[v_sync_polarity] 0 -> vsync-invert, Vertical sync active low  
[v_front_porch] 10 -> vfp, Vertical front porch  
[v_sync_pulse] 10 -> vsync, Vertical sync pulse width  
[v_back_porch] 10 -> vbp, Vertical back porch  
[v_sync_offset_a] 0    
[v_sync_offset_b] 0  
[pixel_rep] 0  
[frame_rate] 58  
[interlaced] 0  
[pixel_freq] 125000000 -> clock-frequency, Display clock frequency (Hz)  
[aspect_ratio] 3  
[-] -> width-mm, Define the screen width in mm  
[-] -> height-mm, Define the screen height in mm  
[-] -> de-invert, Data Enable active low    
[-] -> pixclk-invert, Negative edge pixel clock  
``` 

```
dpi_timings=<hactive> <h_sync_polarity> <hfp> <hsync> <hbp> <vactive>
<v_sync_polarity> <vfp> <vsync> <vbp> <n/a> <n/a> <n/a> <n/a> <n/a> <clockfrequency> <n/a>
```

```
dtoverlay=vc4-kms-dpi-generic
dtparam=hactive=1920,hfp=20,hsync=10,hbp=10
dtparam=vactive=1080,vfp=10,vsync=10,vbp=10
dtparam=clock-frequency=125000000

dtparam=hsync-invert,vsync-invert,de-invert
dtparam=rgb666
```

```
# Configure DPI Video Timings
# RGB 666 CFG 1 (MODE 5)
dpi_output_format=458773  
-> dec 458773 = 0x70015 = 0b00_1_11_0_0_00_00_0_0_0001_0101  
                                              9 8 7  4 3  0   
-> 
dtparam=hsync-invert,vsync-invert,de-invert
dtparam=rgb666

based on:
 0-3   output format
 4-7   RGB order
(8     output enable mode)
 9     invert pixel clock
10,11  -
(12,13 hsync/vsync disabled)
(14    output enable disable)
15     -
16,17  hsync/vsync polarity 
18     output enable invert
19-12  -
```
