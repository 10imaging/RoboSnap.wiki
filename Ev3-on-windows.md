### 1. Bring up the Ev3 and connect via Bluetooth

**First time:**  The first time you use the Ev3 with an new PC (host computer) you will need to do this.

* With a keyboard plugged into the USB slot turn on the Ev3 by pressing the center button.
* From the top level menu select "Wireless and Networks"

![Main menu](https://github.com/10imaging/wiki_images/blob/master/main-menu.png)

* On Ev3 make sure bluetooth device is visible

![Bluetooth visible](https://github.com/10imaging/wiki_images/blob/master/bluetooth-powered-my-computer.png)

* On Windows PC click on "Bluetooth devices Icon on tray"

![Bluetooth icon](https://github.com/10imaging/wiki_images/blob/master/windows_bluetooth.png)

* Show Bluetooth devices

![Bluetooth show ](https://github.com/10imaging/wiki_images/blob/master/windows-show-bluetooth.png)

* Should see "Robo" device - press "Pair" button
![Bluetooth show ](https://github.com/10imaging/wiki_images/blob/master/windows-pair.png)

* Dialog pops up asking for a code - type in a number such as "1234"

On Ev3 a dialog will pop up asking for the number - type "1234".  Note that you will need to connect a USB keyboard for this step.
Another dialog pops up - press Accept
Authorize service for W1 AVRCP - press Accept
All Network connections
Select host PC device
Select "Connect"





[Install](https://github.com/10Imaging/wiki_images/blob/master/Ev3_sd_installation.JPG) the RoboSnap SD card provided.

* With RoboSnap plugged into the USB slot, turn on the Ev3 by pressing the center button.

**First time:**  The first time you use the Ev3 with an new PC (host computer) you will need to do this.

* From the top level menu select "Wireless and Networks"

![Main menu](https://github.com/10imaging/wiki_images/blob/master/main-menu.png)

* Next Select Bluetooth
* and now select "Start Scan"

![Bluetooth scan](https://github.com/10imaging/wiki_images/blob/master/bluetooth-powered-my-computer.png)

* Scroll down to through the list of devices to find your host PC.  If you do not see it, make sure that Bluetooth is enabled on your PC.
* Select the Pair button (Note this will only be seen the first time)
* A dialog will pop up on the Ev3 - press "Accept"

![Bluetooth confirm](https://github.com/10imaging/wiki_images/blob/master/bluetooth-confirm-passkey.png)

* A dialog will also pop on the host PC - select Pair - note your dialog might look slightly different depending on the PC's operating system 

![Bluetooth PC pair](https://github.com/10imaging/wiki_images/blob/master/Pairing-Request.png)

* Now press "Network Connection"

![Bluetooth PC pair](https://github.com/10imaging/wiki_images/blob/master/bluetooth-device-network-connection.png)

* Select Connect.

![Bluetooth connect](https://github.com/10imaging/wiki_images/blob/master/networking-connect-automatically-selected.png)

* Find the IP address of the device by looking at the IPv4 tab.  In this case it is 192.168.2.3

![IPv4 tab](https://github.com/10imaging/wiki_images/blob/master/networking-ipv4-tab.png)

**After the first time:**  Once you have paired your host once, you can follow these steps.

* From the top level menu select "Wireless and Networks"

![Main menu](https://github.com/10imaging/wiki_images/blob/master/main-menu.png)

* Select "All Network Connections"
* You should see the host PC you paired with previously.  If not repeat the steps for first time use.
* Select Connect.

![Bluetooth connect](https://github.com/10imaging/wiki_images/blob/master/networking-connect-automatically-selected.png)

* Verify that the IP address hasn't changed by looking at the IPv4 tab

![IPv4 tab](https://github.com/10imaging/wiki_images/blob/master/networking-ipv4-tab.png)


### 2.  On your host computer bring up Snap! in your browser
Go to http://snap.berkeley.edu/ and select the "Run Snap! now!" button

![Run Now](https://github.com/10imaging/wiki_images/blob/master/runnow.png)

You will now see the Snap! application in your browser window.  Select the icon that looks like a piece of paper on the top left side.

![Snap!](https://github.com/10imaging/wiki_images/blob/master/Snap!shot.png)

Select Import from the File menu and browse to the location of RoboSnapBlocks.xml or example Snap! project

![Import!](https://github.com/10imaging/wiki_images/blob/master/SnapImport.png)

This will import the blocks needed to control the camera as well as the robot.

[Snap! Camera blocks](https://github.com/10Imaging/RoboSnap/wiki/Camera-Blocks-Snap!)

[Snap! Robot blocks](https://github.com/10Imaging/RoboSnap/wiki/Robot-Blocks-Snap!)

### 3.  Using RoboSnap with your Ev3

The Ev3 will automatically launch the application to work with Snap!  It expects that the RoboSnap camera was plugged in when the Ev3 was powered on.  If you have unplugged and re-plugged in the RoboSnap camera you need to follow these directions before Snap! will work.

* Go to the top level main menu (you may need to use the back button (top left) several times to get there) and select "File Browser"
![Main menu](https://github.com/10imaging/wiki_images/blob/master/main-menu.png)
* Select "restart_robosnap"
The screen will go blank and will be ready once back to the file menu.  You can now continue with your Snap! project.
