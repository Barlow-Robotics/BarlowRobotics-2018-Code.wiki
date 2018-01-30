## Overview
In order to operate the Linear Actuator(which is how we control the claw), we treated it as a servo object. To declare it, go to your subsystem (in our case, the claw subsystem) and declare a new Servo.
 
![](https://camo.githubusercontent.com/710542b9e4b4a541df28c175f7ed2320900edaf0/68747470733a2f2f322e62702e626c6f6773706f742e636f6d2f2d392d4d6e354d527a7470592f55674f674750644f6c6e492f41414141414141414355452f59372d6f4e424b6a4534592f73313630302f636c61772e6a7067)

## ClawSubsystem.java

### Var
```Java
public Servo clawActuator = new Servo(RobotMap.CLAW_PORT);
```
This creates a new servo object in which we can extend/contract the linear actuator. The input for declaring a servo object is a port(as int) from the PWM pins.

### Activate claw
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

## Important Links:
* ClawCommand.java: https://github.com/Barlow-Robotics/BarlowRobotics-2018-Code/blob/master/src/org/usfirst/frc/team4572/robot/commands/ClawCommand.java

* ClawSubsystem.java: https://github.com/Barlow-Robotics/BarlowRobotics-2018-Code/blob/master/src/org/usfirst/frc/team4572/robot/subsystems/ClawSubsystem.java