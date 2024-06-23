For detailed instructions, see [manual](http://qdspy.eulerlab.de/installation.html#installation).  
For a newer (quicker) installation procedure, see [below](https://github.com/eulerlab/QDSpy/wiki/Installation#new-quicker-installation-beta).

## Quick installation under Windows (beta)

This is for Windows only; for instructions how to experimentally (!) install QDSpy under Linux, see [here](https://github.com/eulerlab/QDSpy/wiki/Installation-under-Linux-(experimental)). 

__Note:__ _I tested different virtual environments for Python to keep the QDSpy installation isolated from the system but none of these were really convincing. The following procedure works but still requires `pip` for some packages in a `conda` environment._ 

__Note:__ _With v0.91 and higher, the latest release of `pyglet` version 1 (currently v.1.5.29) can be used. Previous releases of QDSpy require `pyglet` v1.4.10. If you use an older QDSpy release, change line for `pyglet` installation below accordingly._

1. Install [Anaconda](https://www.anaconda.com/download) (currently with Python v3.11)

2. Clone the branch of choice to a new location on your drive:  
   ```
   git clone https://github.com/eulerlab/QDSpy.git
   ```
   or    
   ```
   git clone -b experimental https://github.com/eulerlab/QDSpy.git
   ```
3. Change into that folder, create a new conda environment, and activate it:
   ```
   cd qdspy
   conda config --add channels conda-forge
   conda create --name qdspy
   conda activate qdspy
   ```

4. Install packages.
   ```
   conda install pip
   pip install pyglet==1.5.29
   pip install moviepy
   pip install PyQt6
   conda install qt.py
   conda install numpy
   conda install pywin32
   conda install psutil 
   conda install pyserial 
   conda install hidapi
   ```
   If you don't care about the `conda` environment, you can also use the much quicker: 
   ``` 
   pip install -r requirements.txt
   ```

5. Make sure that Windows knows the variable `PYTHONPATH` set to your QDSpy folder.   
To check, use:
   ```
   $env:PYTHONPATH
   ```
   To set the folder (e.g., for `c:\qdspy`), use:
   ```
   [System.Environment]::SetEnvironmentVariable("PYTHONPATH", $env:PYTHONPATH + ";c:\qdspy", [System.EnvironmentVariableTarget]::User)
   ```

### Troubleshooting

- In case `PyQt5` does not load (e.g., `ImportError: DLL load failed while importing QtWidgets [...]`), try reinstalling `PyQt5` from within the conda environment with pip3:  
  ```
  pip3 install PyQt5 --user --ignore-installed
  ```
