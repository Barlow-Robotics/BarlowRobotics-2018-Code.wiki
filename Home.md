# **Welcome to the BarlowRobotics-2018-Code wiki!**
### Here we will explain the coding decisions that we made over the course of the 2018 build season.


**Drive Train: Mecanum Wheels**
We made use of WPILib's mecanum drive class, and included a subsystem and command. In order to declare a mecanum drive, go to your Drive Subsystem and declare it, first as a variable and then in a method, which you will execute in the Drive Command. 

`	
public static MecanumDrive m_robotDrive = new MecanumDrive(frontLeftMotor, frontRightMotor, backLeftMotor, backRightMotor);
`
`    public static void mecanumDrive() {
    	
    //Tell Robot to drive
    m_robotDrive.driveCartesian(OI.getPlaystationY(), OI.getPlaystationX(), OI.getPlaystationZ(), 0);
    }
    `