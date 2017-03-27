The robot can be scripted like an industrial robot to move around and do thinks. Right now the scripting is very minimal. The program is a basic text file which python runs through and executed commands in sequence. 
```
GRIPPER OPEN
GOTO 1PREPICK
GOTO 1PICKLIFT
GOTO 1PICK
GRIPPER CLOSE
SLEEP 1
```
In the above basic program the robot moves to separate points one after the other. There is no delay between point interpolation. All current commands that exist are shown above. All commands must be caps, sorry. 

| Command | Function |
| ------ | ------|
| SLEEP | Sleeps for seconds indicated in string (unit) |
| GOTO | Goes to a point defined in point file |
| GRIPPER | Opens or closes the gripper|

# Running a Script
robot.py will look for a script in the examples folder named run.rbt. This file is where your script should be written. Also located in this directory there should be a file named points.ini. This file contains points that you have created in the past using the joystick.

* Pressing Y will run the program examples/run.rbt
* Pressing B will create a new point (terminal will prompt for point name) 

