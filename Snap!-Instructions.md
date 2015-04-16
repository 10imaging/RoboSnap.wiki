### 1.  Download the example snap projects
* [download zip file](https://github.com/10Imaging/RoboSnap/archive/master.zip)

### 2.  On your host computer bring up Snap! in your browser
* Go to http://snap.berkeley.edu/ and select the "Run Snap! now!" button

![Run Now](https://github.com/10imaging/wiki_images/blob/master/runnow.png)

* You will now see the Snap! application in your browser window.  Select the icon that looks like a piece of paper on the top left side.

![Snap!](https://github.com/10imaging/wiki_images/blob/master/Snap!shot.png)

* Select Import from the File menu and browse to the location of RoboSnapBlocks.xml that you downloaded from the zip file in step 1 to import the Snap! blocks or import one of the example projects.

![Import!](https://github.com/10imaging/wiki_images/blob/master/SnapImport.png)

This will import the blocks needed to control the camera as well as the robot.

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