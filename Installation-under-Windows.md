These are the latest instructions for the QDSpy installation under Windows 11.  
For more details, see [manual](http://qdspy.eulerlab.de/installation.html#installation).  
For installation instructions under Linux, see [here](https://github.com/eulerlab/QDSpy/wiki/Installation-under-Linux-(experimental)). 

## Installation under Windows 11

__Note:__ _I tested different virtual environments for Python to keep the QDSpy installation isolated from the system but none of these were really convincing. The following procedure works but still requires `pip` for some packages in a `conda` environment._ 

__Note:__ _With v0.91 and higher, the latest release of `pyglet` version 1 (currently v.1.5.29) can be used. Previous releases of QDSpy require `pyglet` v1.4.10. If you use an older QDSpy release, change line for `pyglet` installation below accordingly._

### Using standard Python 
1. Install Python from [python.org](https://www.python.org/)

2. Make sure that `pip` and `virtualenv` are up to date
   ```
   python.exe -m pip install --upgrade pip
   pip install virtualenv
   ```

3. Clone the branch of choice to a new location on your drive:  
   ```
   git clone https://github.com/eulerlab/QDSpy.git
   ```
   or 
   ```
   git clone -b experimental https://github.com/eulerlab/QDSpy.git
   ```

4. Change into that folder, create a new virtual environment, and activate it. The powershell command is only needed, if activating the environment fails due to safety restrictions.
   ```
   cd QDSpy
   python -m venv qdspy
   powershell -ExecutionPolicy Bypass
   .\qdspy\Scripts\activate
   ```

5. Install packages.
   ```
   pip install -r requirements.txt
   ```

6. Make sure that Windows knows the variable `PYTHONPATH` set to your QDSpy folder.   
To check, use:
   ```
   $env:PYTHONPATH
   ```
   To set the folder (e.g., for `c:\qdspy`), use:
   ```
   [System.Environment]::SetEnvironmentVariable("PYTHONPATH", $env:PYTHONPATH + ";c:\qdspy", [System.EnvironmentVariableTarget]::User)
   ```

### Using the Anaconda distribution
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
   pip install moviepy<2
   pip install PyQt6
   conda install numpy
   conda install pywin32
   conda install psutil 
   conda install pyserial 
   conda install hidapi
   conda instal pygame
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

- In case installing a package with `conda` does not work, try `pip` instead (see note above).
