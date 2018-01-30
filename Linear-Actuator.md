# Linear Actuator
## Coding
In order to operate the Linear Actuator, we treated it as a servo object. To declare it, go to your subsystem (in our case, the claw subsystem) and declare a new Servo. 

```Java
public Servo clawActuator = new Servo(RobotMap.CLAW_PORT);
```
Then, create a method which sets the speed to an input parameter. 
```Java
    public void actuateClaw(double speed) {
    	clawActuator.set(speed);
    }
```
In your linear actuator's command, be sure to declare the bounds of the linear actuator, such that 1 is the outmost position and 0 is the innermost. Do this in the initialize() method!
```Java
Robot.clawSubsystem.clawActuator.setBounds(2.0, 2.0, 1.5, 1.0, 1.0);

```

Finally, call your actuation method and set the speed. 
```Java
Robot.clawSubsystem.actuateClaw(1.0);
```

## Wiring
The linear actuator plugs directly into the PWM ports on the roboRIO. 