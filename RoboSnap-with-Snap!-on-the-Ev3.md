### 1. Bring up the Ev3 and connect via Bluetooth
Use the RoboSnap SD card provided or if you are an advanced user you can build your own SD card with instructions from [Ev3Dev](http://www.ev3dev.org/). 
 
1- Turn on the Ev3 by pressing the center button.

* Select Bluetooth
* Select visible

2- On host computer bring up Bluetooth from System Preferences

* You should see the ev3dev device.  Press Pair

3- On Ev3 accept pairing

4 - Use back button and select network 
* Make sure that Bluetooth is selected
* Select Manage connections.
* Choose the computer you just paired with
* Go to the IPv4 menu and select change
* Select the host device to set defaults
* Select Connect.
* Note the IP address that was selected.  For Mac the default is 192.168.2.3

### 2.  Log into Ev3 from host computer
####On your host computer, bring up a [terminal](https://github.com/10imaging/RoboSnap/wiki/How-to-Bring-up-a-Terminal-Window) window.
Type:

ssh root@192.168.2.3

password: r00tme

(TODO add picture)

You are now connected to the Ev3!

Type:

Robovision_Snap_Ev3_Start.sh

### 3.  On your host computer bring up Snap! in your browser
Go to http://snap.berkeley.edu/ and select the "Run Snap! now!" button

![Run Now](https://github.com/10imaging/RoboSnap/blob/master/Images/runnow.png)

You will now see the Snap! application in your browser window.  Select the icon that looks like a piece of paper on the top left side.

![Snap!](https://github.com/10imaging/RoboSnap/blob/master/Images/Snap!shot.png)

Select Import from the File menu and browse to the location of RoboSnapBlocks.xml

![Import!](https://github.com/10imaging/RoboSnap/blob/master/Images/SnapImport.png)

This will import the blocks needed to control the camera as well as the robot.

[Snap! Camera blocks](https://github.com/10imaging/RoboSnap/wiki/Snap-Camera-Blocks)

[Snap! Robot blocks](https://github.com/10imaging/RoboSnap/wiki/Snap-Robot-Blocks)
