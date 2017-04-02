### 0. Assemble and bring up your BrickPi with your RaspberryPi (if this hasn't been done already)
Follow the [directions](http://www.dexterindustries.com/BrickPi/getting-started/basics) from BrickPi to assemble your case. Use the SD card provided with RoboSnap, or if you are an advanced user you can follow the [directions](http://www.dexterindustries.com/BrickPi/getting-started/pi-prep/) provided with the BrickPi.  Complete all steps up to the step to "Programming Your Robot".  Note that for Snap you need to run SSH. 

Power:  Raspberry Pi can be connected via USB for power while programming or with 8xAA batteries for robot use

Connectivity:  Need a Wifi dongle plugged into the RaspberryPi.  This is for ssh use for programming and later to control your robot.  To setup Wifi for the first time connect Raspberry Pi to monitor (via HDMI) and connect a USB keyboard and mouse (probably need a USB hub with this many USB devices).  Do the WifiConfig from the Raspberry Pi.

### 1.  Plug your RoboSnap camera into the USB slot of the Rasbperry Pi.  
[Help finding USB slots](https://github.com/10imaging/RoboSnap/wiki/USB-Instructions-for-Raspberry-Pi)
### 2.  Run Snap! script on Raspberry Pi
####On your host computer, bring up a [terminal](https://github.com/10imaging/RoboSnap/wiki/How-to-Bring-up-a-Terminal-Window) window.
Type:

ssh pi@raspberrypi.local

password: raspberry 

![BrickPi Snap](https://github.com/10imaging/wiki_images/blob/master/BrickPiSnap.png)

You are now connected to the BrickPi!

Type:

Robovision_Snap_BrickPi_Start.sh

### 3.  On your host computer bring up Snap! in your browser
Go to http://snap.berkeley.edu/ and select the "Run Snap! now!" button

![Run Now](https://github.com/10imaging/wiki_images/blob/master/runnow.png)

You will now see the Snap! application in your browser window.  Select the icon that looks like a piece of paper on the top left side. 

![Snap!](https://github.com/10imaging/wiki_images/blob/master/Snap!shot.png)

Select Import from the File menu and browse to the location of RobovisionSnap.xml

![Import!](https://github.com/10imaging/wiki_images/blob/master/SnapImport.png)

This will import the blocks needed to control the camera as well as the robot.

[Snap! Camera blocks](https://github.com/10imaging/RoboSnap/wiki/Snap-Camera-Blocks)

[Snap! Robot blocks](https://github.com/10imaging/RoboSnap/wiki/Snap-Robot-Blocks)

 