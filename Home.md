Welcome to the RXB1 Software
Check out the links at the side for details

In order to use this software you must first have the [SlushEngine Libraries](https://github.com/Roboteurs/slushengine) installed. 
* [Controller Usage](https://github.com/Roboteurs/rbx1-software/wiki/Controller-Usage)
* [Creating Points](https://github.com/Roboteurs/rbx1-software/wiki/Creating-and-Moving-to-Points)
* [Scripting the Robot](https://github.com/Roboteurs/rbx1-software/wiki/Scripting-the-Robot)
* [Create your own function](https://github.com/Roboteurs/rbx1-software/wiki/Creating-your-own-functions)
* [Features to be added](https://github.com/Roboteurs/rbx1-software/wiki/Features-to-be-Added)
# Running The Robot
Start the robot program by doing the following
```sh
$ git clone https://github.com/Roboteurs/rbx1-software
$ cd rbx1-software
$ python3 robot.py
```
# Using the Robot
1. The joystick can be used at all times to move the robot around
2. Before doing anything with the robot move it to a home position and press 'start' button. This position can be anything as long as it is the same each time the robot is booted
3. Move the robot to different points and record them using the 'B' button
4. When you are done creating points press 'Ctrl-C' to end the program
5. Open up the points.ini file and look at the points you created
```sh
$ nano examples/points.ini
```
6. Make a script called run.rbt, or just edit the existing one. 
7. To play the script run robot.py again and home the robot. 
8. Press the Y button and the robot will run the script once. 

