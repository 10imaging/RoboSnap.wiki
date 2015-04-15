### 1. Bring up the Ev3 and connect via Bluetooth
Use the RoboSnap SD card provided or if you are an advanced user you can build your own SD card with instructions from [Ev3Dev](http://www.ev3dev.org/). 
 
First time use.  The first time you use the Ev3 with an new PC (host computer) you will need to do this.

1- Turn on the Ev3 by pressing the center button.

* From the top level menu select "Wireless and Networks"
* Next Select Bluetooth
* and now select "Start Scan"

![Bluetooth scan](https://github.com/10imaging/wiki_images/blob/master/bluetooth-powered-my-computer.png)

* Scroll down to through the list of devices to find your host PC.  If you do not see it, make sure that Bluetooth is enabled on your PC.
* Select the Pair button (Not this will only be seen the first time)
* A dialog will pop up on the Ev3 - press "Accept"

![Bluetooth confirm](https://github.com/10imaging/wiki_images/blob/master/bluetooth-confirm-passkey.png)

* A dialog will also pop on the host PC - select Pair - note your dialog might look slightly different depending on the PC's operating system 

![Bluetooth PC pair](https://github.com/10imaging/wiki_images/blob/master/bluetooth-confirm-passkey.png)

* Now press "Network Connection"

![Bluetooth PC pair](https://github.com/10imaging/wiki_images/blob/master/bluetooth-device-network-connection.png)

Continue to Step 2.

Once you have paired your host once, you can follow these steps.
1- Turn on the Ev3 by pressing the center button.
* From the top level menu select "Wireless and Networks"

2 - You should now be on a menu that looks like
![Bluetooth connect](https://github.com/10imaging/wiki_images/blob/master/bluetooth-connect-automatically-selected.png)

* Select Connect.
* Find the IP address of the device by looking at the IPv4 tab

![IPv4 tab](https://github.com/10imaging/wiki_images/blob/master/networking-ipv4-tab.png)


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

![Run Now](https://github.com/10imaging/wiki_images/blob/master/runnow.png)

You will now see the Snap! application in your browser window.  Select the icon that looks like a piece of paper on the top left side.

![Snap!](https://github.com/10imaging/wiki_images/blob/master/Snap!shot.png)

Select Import from the File menu and browse to the location of RoboSnapBlocks.xml

![Import!](https://github.com/10imaging/wiki_images/blob/master/SnapImport.png)

This will import the blocks needed to control the camera as well as the robot.

[Snap! Camera blocks](https://github.com/10imaging/RoboSnap/wiki/Snap-Camera-Blocks)

[Snap! Robot blocks](https://github.com/10imaging/RoboSnap/wiki/Snap-Robot-Blocks)