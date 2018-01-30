# Drive Train

## Coding
We made use of WPILib's mecanum drive class, and included a subsystem and command. In order to declare a mecanum drive, go to your Drive Subsystem and declare it, first as a variable and then in a method, which you will execute in the Drive Command. 

The first step is to declare the motor controllers in your drive subsystem. 
```Java
public static Spark frontLeftMotor = new Spark(RobotMap.FRONT_LEFT_MOTOR_PORT);
public static Spark frontRightMotor = new Spark(RobotMap.FRONT_RIGHT_MOTOR_PORT);
public static Spark backLeftMotor = new Spark(RobotMap.BACK_LEFT_MOTOR_PORT);
public static Spark backRightMotor = new Spark(RobotMap.BACK_RIGHT_MOTOR_PORT);
```

```Java
public static MecanumDrive m_robotDrive = new MecanumDrive(frontLeftMotor, frontRightMotor, backLeftMotor, backRightMotor);
  public static void mecanumDrive() {

    //Tell Robot to drive
    m_robotDrive.driveCartesian(OI.getPlaystationY(), OI.getPlaystationX(), OI.getPlaystationZ(), 0);
    }
```
Be sure to declare all of your ports in the Robot Map.

## Wiring
Plug each of your motors into motor controllers. These can be Sparks, Talons, Victors, etc. but be sure to include which you use in the code. 