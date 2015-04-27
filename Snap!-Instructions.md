### 1.  Download the example snap projects
* [download zip file](https://github.com/10Imaging/RoboSnap/archive/master.zip)
This will copy the RoboSnap-master.zip file to your computer.  Click on this file to unzip it and note where it is located - for example downloads/RoboSnap-master.

### 2.  On your host computer bring up Snap! in your browser
* Type http://snap.berkeley.edu/run in your browser

* You will now see the Snap! application in your browser window.  Select the icon that looks like a piece of paper on the top left side.

![Snap!](https://github.com/10imaging/wiki_images/blob/master/Snap!shot.png)

* Select Import from the File menu and browse to the location of Basic.xml from the zip file you downloaded in step 1 (for example Downloads/RoboSnap-master/examples/snap_projects/Basic.xml).  This will help you get the basic camera and motor control.  You can also try other examples from the download or start with the basic blocks from RoboSnapBlocks.xml. 

![Import!](https://github.com/10imaging/wiki_images/blob/master/SnapImport.png)

The following examples are described in further detail.  Basic is recommended for your first time.

[Snap! Basic example](https://github.com/10Imaging/RoboSnap/wiki/Snap!-Basic-example)


* For Snap! to communicate with your robot you will need to set the "robot" variable to either the name of the device (robo.local) or to the ip address that was set during the setup process.

![robot local](https://github.com/10imaging/wiki_images/blob/master/snap_robot_local.png)

![robot ipaddr](https://github.com/10imaging/wiki_images/blob/master/snap_robot_ip_address.png)

[Snap! Camera blocks](https://github.com/10Imaging/RoboSnap/wiki/Camera-Blocks-Snap!)

[Snap! Robot blocks](https://github.com/10Imaging/RoboSnap/wiki/Robot-Blocks-Snap!)

### 3.  Using RoboSnap with your Ev3

The Ev3 will automatically launch the application to work with Snap!  It expects that the RoboSnap camera was plugged in when the Ev3 was powered on.  If you have unplugged and re-plugged in the RoboSnap camera you need to follow these directions before Snap! will work.

* Go to the top level main menu (you may need to use the back button (top left) several times to get there) and select "File Browser"
![Main menu](https://github.com/10imaging/wiki_images/blob/master/main-menu.png)
* Select "restart_robosnap"
The screen will go blank and will be ready once back to the file menu.  You can now continue with your Snap! project.