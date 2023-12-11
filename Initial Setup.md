### Part 1: Jetson AGX Xavier setup
#### Section 1: Jetson AGX Xavier Setup Initialization
These are the steps to get the Xavier's setup and ready for experimentation:
1. Acquire a computer running Ubuntu 18.04 (hereby referred to as system) [can be a VM or a physical system]
2. Run `sudo apt-get update` && `sudo apt-get upgrade` to ensure the system is at its latest possible version
3. Connect the Xavier AGX (hereby referred to as AGX) to power, and using the USB-C port connect to the system
	1. Use the USB-C port on the opposite side of the power barrel plug
	2. The most common failure point in the setup process in my experience has been the flashing of the AGX, so ensure that the USB card/device being passed through to the system is stable and if possible use a physical device to ensure maximum stability and chance of success
4. Download and install Nvidia SDK manager (requires an Nvidia Developer Account (it’s free))
	1. Read through all the T&C, then sign in using your NVidia account
	2. Uncheck Host PC (unless you want to use it for CUDA development and have an Nvidia GPU attached)
	3. Proceed to step 2 (in the UI)
5. Press the power and recovery mode (two buttons closest to the USB-C port above) to put the Jetson AGX Xavier into *force-recovery mode*
6. Make sure that the SDK Manager is installing all that you need (Jetpack + CUDA stuff), agree to the license and click the big green button that says proceed to step 3
	1. This will download the Jetson OS Image, compile it for our specific version
	2. Then start flashing the AGX (this is the longest and most vulnerable state)
	3. Then it will install all of the CUDA toolkits on the AGX (Very important phase but more stable as the OS is already installed)
7. Boot into the Xavier AGX and connect it to Internet (Ethernet preferred) connect a keyboard and mouse (dongle required as it only has 2 USB-C ports), connect it to a display HDMI/VGA
8. Set up the user account, run the command `sudo apt-get update` and follow instructions to update all tools
9. Run the command `sudo apt-get upgrade` and follow instructions to upgrade all tools
10. Ensure **python 3** is installed by running the command `python3 --version` if you get an output, it is installed and proceed to step 
	1. Python3 is not installed: install using the command `sudo apt-get install python3`
	2. Python3 is installed and all packages are updated to the latest version. Install the wheel package using `pip3 install wheel`
11. Install the Jetson.GPIO package with the command `pip3 install Jetson.GPIO`
12. You will need to install **numpy** and **cython** using the commands `pip3 install numpy` and then `pip3 install cython`
13. Use the command `cd /usr/local/zed` and then run `python3 get_python_api.py` to install the python api for the ZED SDK.
14. Use the command `curl -L https://download.stereolabs.com/zedsdk/3.4/jp44/jetsons -o ZED-SDK.run` to download the ZED SDK, then change permissions so you can run the file by using the command `chmod u+x ZED-SDK.run`, then run the file. This will install the ZED SDK.
	1. The most important thing when downloading the ZED SDK is to ensure it’s for the right Jetpack version. They’ve released an SDK for Jetpack 4.5 but since we have 4.4 installed, we’re download the correct one for 4.4
	2. Makes sure to install the Python API
	3. If the download stalls, make sure your wifi network isn’t the problem - we had to use a hotspot while at university due to network restrictions
15. Visit the [GitHub page](https://github.com/NVIDIA/jetson-gpio) for the Jetson.GPIO package and follow the instructions for setting user permissions
16. Follow [instructions](https://docs.github.com/en/free-pro-team@latest/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) to make an SSH key, adding it to your account in GitHub and use it to authenticate with GitHub.
17. Git clone our repository: `git clone https://github.com/ashwinashok/vlcracecar`

####Section 1.2: Installing requirements.txt :
Downloading the requirements and packages which includes  the ADC driver module, led matrix driver module and sub-packages.
Requirements also include packages needed to upload data into the google drive.
Navigate into the vlcracecar directory and next is to download all requirements:
`pip install -r requirements.txt`
Once the installation is completed, all modules should be installed.

####Section 2: Tools Package
To install the tool package, navigate to vlrcacecar directory put this:
`pip3 install vlcracecar/Tools`

#### Section 2.1: Initiating fixed parameters under Tools/Config.py
The config files can be accessed anywhere in the vlc racecar directory. A config file is included to that static parameters can be set without searching extensively into other subscripts. 
Static files includes:
All addresses for the led matrix.
Address for photodiode ADC driver.
GPIO Pin number for the Main rear LED.
USB port name for our rplidar
Set frequency to transfer data, if None was passed.
Google drive api key name
Google drive folder to upload file into.
You can alter these parameters easily without navigating through the scripts.

#### Section 2.2: Understanding Tool/main\_matrix.py

Based on our setup’s battery specs (see setup), we had some constraints/ limit on the amount of led matrix we could power at a time.
The main\_matrix.py contains some patterns you can use so that we can avoid powering off 
