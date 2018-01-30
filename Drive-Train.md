
## Coding
We made use of WPILib's mecanum drive class, and included a subsystem and command. In order to declare a mecanum drive, go to your Drive Subsystem and declare it, first as a variable and then in a method, which you will execute in the Drive Command. 

### Vars
declare the motor controllers in your drive subsystem. 
```Java
public static Spark frontLeftMotor = new Spark(RobotMap.FRONT_LEFT_MOTOR_PORT);
public static Spark frontRightMotor = new Spark(RobotMap.FRONT_RIGHT_MOTOR_PORT);
public static Spark backLeftMotor = new Spark(RobotMap.BACK_LEFT_MOTOR_PORT);
public static Spark backRightMotor = new Spark(RobotMap.BACK_RIGHT_MOTOR_PORT);
```
We used Spark motor controllers on the bot in 2018. We declare the object 4 times, each one is for each different motor used in the drive train.
Each name correlates to the respective motor on the bot. The input for declaring a Spark Object is a port that is defined in our [RobotMap Class File](https://github.com/Barlow-Robotics/BarlowRobotics-2018-Code/blob/master/src/org/usfirst/frc/team4572/robot/RobotMap.java).

### Declare Mecanum Drive
```Java
public static MecanumDrive m_robotDrive = new MecanumDrive(frontLeftMotor, frontRightMotor, backLeftMotor, backRightMotor);
```
You declare MecanumDrive objects with the input of each motor controller objects in the order of: Front Left, Front Right, Back Left, Back Right.

### Calling Mecanum Drive
```Java
  public static void mecanumDrive() {

    //Tell Robot to drive
    m_robotDrive.driveCartesian(OI.getPlaystationY(), OI.getPlaystationX(), OI.getPlaystationZ(), 0);
    }
```
This method is called each time the Drive Command's `execute()` is called.

This inputs for the driveCartesian is the playstation Controllers' joystick Y Axis, X Axis, Z Axis, And then the Gyro reading. We didn't use a gyro this year we just input the value 0.

## Wiring
Plug each of your motors into motor controllers. These can be Sparks, Talons, Victors, etc. but be sure to include which you use in the code. Then plug the motor controllers into the PWM ports on the roboRIO. 

![](https://lh5.googleusercontent.com/AvHqMRMMMa94q4JWRLfaIx0TosO2TIiBUv56EJat4tS8N8bIhKTUOV1PopEy-TN2GJUHAyTcR5jt_B9jIoFe=w1366-h613-rw)

![](https://lh4.googleusercontent.com/pplaewCw-JIMUsFU9P6x2YoglvBXdSZNOhkm2HmXhua4anyX9RrwGHtE1-OyqgKQ4i7jJxZItnf4eW6Zkqmg=w1366-h613-rw)

## Important Links
* Link to how to program mecanum drive: http://wpilib.screenstepslive.com/s/currentCS/m/cpp/l/241862-driving-a-robot-using-mecanum-drive

* DriveCommand.java: https://github.com/Barlow-Robotics/BarlowRobotics-2018-Code/blob/master/src/org/usfirst/frc/team4572/robot/commands/DriveCommand.java

* DriveSubsystem.java: https://github.com/Barlow-Robotics/BarlowRobotics-2018-Code/blob/master/src/org/usfirst/frc/team4572/robot/subsystems/DriveSubsystem.java
