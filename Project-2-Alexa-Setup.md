# Setting up Alexa on a Raspberry Pi 2
## Initial Setup
* Download and flash latest version of Raspberry Pi OS available [here](https://www.raspberrypi.org/software/operating-systems/). I chose the desktop without additional software version
* Using a monitor follow install procedures including updating software
* Write down IP address, mine was assigned 192.168.1.235 by DHCP
* Start SSH server with ```sudo systemctl start sshd && sudo systemctl enable sshd```
* Run ```sudo apt install gstreamer1.0-alsa gstreamer1.0-tools gstreamer1.0-plugins-ugly```
* Next the swap needs to be increased to at least 1 gigabyte because the compiling process uses about 1.4 GB of ram and the Pi 2 only has 1GB with 100MB swap by default
* First run ```sudo dphys-swapfile swapoff```
* Then edit /etc/dphys-swapfile changing the value of "CONF_SWAPSIZE" like ```CONF_SWAPSIZE=1024``` for 1 GB
* Run ```sudo dphys-swapfile setup && sudo dphys-swapfile swapon```
* Reboot
## Amazon Developer Account
* Log in to or create an Amazon account that will be enabled as a developer account link [here](https://developer.amazon.com/login.html)
* After creation of the account select the Alexa tab at the top of the page
* Click then on the "PRODUCTS" button on that page followed by the "CREATE PRODUCT"
* Set the name to something memorable, ditto with the ID, Product Type to "Device with Alexa built-in", no to companion app, Product Category is "Other" entering "Raspberry Pi", and finally a description
* In the next section select "Touch-Initiated" and "Hands-Free", no need for an image, no for commercial distribution, no for business, no for AWS IoT Core, and no for under 13
* On the next page click "CREATE SECURITY PROFILE" then enter a memorable name and description
* Next click on the "Other Devices and Platforms" tab in the "Platform Information" section, then create a client ID and hit "GENERATE ID"
* Then download the created config.json file and save it to your computer, the click I Agree and Finish to end the creation
* Next visit ["Login with Amazon" homepage](https://developer.amazon.com/lwa/sp/overview.html)
* Select your security profile and hit confirm
* Finally set the consent URL to either your personal or a nonexistent one, as it only matters for commercial distribution
## Installing Alexa
* First run this command in the /home/pi directory ```wget https://raw.githubusercontent.com/alexa/avs-device-sdk/master/tools/Install/setup.sh && wget https://raw.githubusercontent.com/alexa/avs-device-sdk/master/tools/Install/genConfig.sh && wget https://raw.githubusercontent.com/alexa/avs-device-sdk/master/tools/Install/pi.sh``` 
* Then copy the config.json file to /home/pi either by scp or copy and paste
* Run the command ```bash setup.sh config.json```
* This will appear shortly with a prompt asking if you agree to the license
* After the script installs necessary components another license prompt will appear, agree to that as well
* Go out for a walk while your 900 MHZ Raspberry Pi 2 takes two hours to compile Alexa
* After compile run the startsample.sh script that was created, there will be a lot of log messages and we need to scroll through and find one that looks like this
```
##################################
#       NOT YET AUTHORIZED                      #
##################################

#############################################################################
#       To authorize, browse to: 'https://amazon.com/us/code' and enter the code: {XXXX}          #
#############################################################################
```
* Enter the generated code at [this site](https://amazon.com/us/code) then wait for the servers to authorize your device
* Upon successful validation you will have a working Alexa