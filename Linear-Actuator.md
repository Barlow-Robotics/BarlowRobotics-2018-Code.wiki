## Overview
In order to operate the Linear Actuator, we treated it as a servo object. To declare it, go to your subsystem (in our case, the claw subsystem) and declare a new Servo.

**Note: The year that we first used the linear actuator(2018 AKA the year this wiki was created), we used it for a claw to grab objects which is why in the source code the class files are under the name of claw command than things of that nature.**

## ClawSubsystem.java

### Var
```Java
public Servo clawActuator = new Servo(RobotMap.CLAW_PORT);
```
This creates a new servo object in which we can extend/contract the linear actuator. The input for declaring a servo object is a port(as int) from the PWM pins.

### Use LinearActuator
```Java
    public void actuateClaw(double distance) {
    	clawActuator.set(distance);
    }
```
Here we set the servo object to the defined distance called by the ClawCommand. It is called each time the `execute()` method is called in the ClawCommand.

## ClawCommand.java
### SetBounds
```Java
Robot.clawSubsystem.clawActuator.setBounds(2.0, 2.0, 1.5, 1.0, 1.0);
```
//TODO add a part about the setBounds() method

### Vars
```Java
    double oldextension = 10000;
    double extension = 0;
```
Here we have 2 variables, one called oldextension, the other extension. Extension is the current desired extension of the linear actuator and the old extension is the desired extension last loop. We do this so that we don't put too much stress on the actuator and only send a new signal once the desired value has changed.

## Move the Actuator
```Java
    // Called repeatedly when this Command is scheduled to run
    protected void execute() {
    	if(OI.playstation.getRawButton(5)) { //Move up if button 5 is pressed
    		extension += 0.005;
    	}
    	else if(OI.playstation.getRawButton(6)) { //Move down if button 6 pressed
    		extension -= 0.005;
    	}
    	if(oldextension != extension) {
    	Robot.clawSubsystem.claw(extension);
    	oldextension = extension;
    	}
    }
```
Finally, call your actuation method and set the distance based off wether or not you tell it to extend(on playstation button 5 being pressed) and contract(on playstation button 6 being pressed).

## Wiring
The linear actuator plugs directly into the PWM ports on the roboRIO. 

![](https://lh3.googleusercontent.com/kY01Ubkt8jJ0Jsyo3_LWFKT4aDj68mTRrvDhOIoUQX2PjnRU5D0UJq7-oKMVbPPlMH3wOogMUuFHBgpCMV4v=w1366-h613-rw)

## Important Links:
* ClawCommand.java: https://github.com/Barlow-Robotics/BarlowRobotics-2018-Code/blob/master/src/org/usfirst/frc/team4572/robot/commands/ClawCommand.java

* ClawSubsystem.java: https://github.com/Barlow-Robotics/BarlowRobotics-2018-Code/blob/master/src/org/usfirst/frc/team4572/robot/subsystems/ClawSubsystem.java