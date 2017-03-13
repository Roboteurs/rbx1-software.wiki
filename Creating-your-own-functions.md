The code to drive the robot is very simple, so it is easy to add your own functions. If you want to add your own function. Lets say we want to make a function called GRIPPER_PRECISE, this function is going to precisely move the gripper instead of opening and closing it. Open up robot.py and find this section of code
```py
def runProgram():
    with open("example/run.rbt") as programfile:
        i = 0
        for line in programfile:
            print("N" + str(i) + ":" + line)
            i += 1
            lineinfo = line.rstrip('\n').split(' ')
            if lineinfo[0] == "GOTO":
                moveFilePoint(lineinfo[1])
            if lineinfo[0] == "SLEEP":
                waitForRobot()
                time.sleep(int(lineinfo[1]))
            if lineinfo[0] == "GRIPPER":
                waitForRobot()
                if lineinfo[1] == "OPEN":
                    pwm.start(7)
                if lineinfo[1] == "CLOSE":
                    pwm.start(17)
            if lineinfo[0] == "EXIT":
                break
```

Looking at this code we can see that all it is doing it looking at the line in the file run.rbt and interpreting whatever it sees. So all we need to do it look for our new command. Variables included in the line will be featured as an index of lineinfo variable. 

```py
if lineinfo[0] == "GRIPPER_PRECISE":
     waitForRobot()
     pwm.start(int(lineinfo[1]))
```

Now we can add calls in out program that move the robots gripper by some PWM value that the Pi is outputting to the gripper. Real units can be assigned to this if needed. 