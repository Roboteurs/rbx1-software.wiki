# Creating a point

Once the robot has been homed (using the 'start' button on the controller) we can go about making points. This is done by move the robot to a desired location with the joystick. Keep in mind that you can separate a robots movements into multiple points to avoid obstacles. 

Once you are at a point press the 'B' button. You will be asked: 
```sh
$ Name Point (no spaces):
```
Type in the name of a point and hit enter. It is good practice to keep the name of the point in capital letters for this application. Now your point has been saved to points.ini. In another terminal you can run the following script to see your points as you create them. 
```sh
$ tail -f example/points.ini
```

# Replay or Test a Point

At any point you can test points that have been created. To do this press the button 'X' and it will prompt for the name of a point. Enter the name of the point and the robot will go to it. This is a way of testing the sequence of your program. 
```sh
$ Go To Point (no spaced): EXIT
```
This will cancel the goto command.    