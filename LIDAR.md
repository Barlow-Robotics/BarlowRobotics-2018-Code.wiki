This year we got the new LIDAR v3 sensor. It uses light to find the distance of an object. This by far took the longest for us to figure out and program.

# How we Programmed it

## History/Troubleshooting
At first we tried to use a method of getting data from the MXP pinout on the roboRIO. This was very difficult and we could never get it to send any input than 0. 
   1. The way we wired it up at first was having the LIDAR being powered with the VRM(Voltage regulator Module). This didn't work. We then went to using the MXP connector to power it using `pins 1 and 2`. This was incorrect and we shoud have caught it sooner with the datasheet for the RoboRIO MXP connector: http://www.ni.com/pdf/manuals/374474a.pdf#page=8. We then switched to `pins 1 and 8`. 

   2. Don't ask us how, but for some reason after changing this we would get a reading from the LIDAR that was not 0 but instead 1285. We still don't know the significance of this number but this is the only number that we got. Keep in mind that we were still using the MXP/I2C connector(`pins 34 and 32`). After a while of messing around with the code(Nothing noteworthy), We were able to get it to print out the ACTUAL distance on the startup of the LIDAR only ~10% of the time. This is as far as we could get using I2C input.

## Coding For the LIDAR
First of all, [here](https://github.com/Barlow-Robotics/BarlowRobotics-2018-Code/blob/master/src/org/usfirst/frc/team4572/robot/subsystems/LIDARSubsystem.java) is the link to the code for the LIDAR as we will be referencing it in this section.

We coded it for PWM input, more specifically, the DIO pins on the roboRIO.
### Vars
```Java
    private static final int CALIBRATION_OFFSET = -10;
    private Counter counter;
```
The **CALIBRATION_OFFSET** is a integer that we use to offset the readings of the LIDAR. In the model that we got, by default the sensor was reading distances as being 10 cm further. This is why we have it set to -10;

The **Counter** is the Object that reads the data sent by the LIDAR over the DIO. Here is the link to the [JavaDoc](http://first.wpi.edu/FRC/roborio/release/docs/java/edu/wpi/first/wpilibj/Counter.html).

### Initializer

```Java
    public void initLIDAR(DigitalSource source) {
    	counter = new Counter(source);
        counter.setMaxPeriod(1.0);
        // Configure for measuring rising to falling pulses
        counter.setSemiPeriodMode(true);
        counter.reset();
    }
```
**Params:**
source: The DigitalInput or DigitalSource where the LIDAR-Lite is attached (ex: new DigitalInput(9))
This just initializes the counter object on the inputed source.

### Get Distance in Centimeters

```Java
    public double getDistanceCm(boolean rounded) {
    	double cm;
    	/* If we haven't seen the first rising to falling pulse, then we have no measurement.
    	 * This happens when there is no LIDAR-Lite plugged in, btw.
    	 */
    	if (counter.get() < 1) {
    		if (printedWarningCount-- > 0) {
    			System.out.println("LidarLitePWM: waiting for distance measurement");
    		}
    		return 0;
    	}
    	/* getPeriod returns time in seconds. The hardware resolution is microseconds.
    	 * The LIDAR-Lite unit sends a high signal for 10 microseconds per cm of distance.
    	 */
    	cm = (counter.getPeriod() * 1000000.0 / 10.0) + CALIBRATION_OFFSET;
    	if(!rounded) {
    	return cm;
    	}else {
       	return  Math.floor(cm*10)/10;
    	}
    }
```
**Params:**
rounded: Get distance in Centimeters as rounded to the nearest tenth?

**Returns:**
The Distance reading from LIDAR in Centimeters

This is the base method in which every other method is based off(besides the initializer). It counts the signals from the LIDAR to get the reading that it outputs.

### Get Distance in Inches

```Java
    public double getDistanceIn(boolean rounded) {
    	double in = getDistanceCm(true) * 0.393700787;
    	if(!rounded) {
    	return in;
    	}else {
    	return  Math.floor(in*10)/10;
    	}
    }
```
**Params:**
rounded: Get distance in Inches as rounded to the nearest tenth?

**Returns:**
The Distance reading from LIDAR in Inches

This method just gets the distance in Centimeters and converts it to Inches.


## Important Links:
* Datasheet for LIDAR: https://static.garmin.com/pumac/LIDAR_Lite_v3_Operation_Manual_and_Technical_Specifications.pdf

* Datasheet for RoboRIO: http://www.ni.com/pdf/manuals/374474a.pdf#page=8

* LIDARCommand.java: https://github.com/Barlow-Robotics/BarlowRobotics-2018-Code/blob/master/src/org/usfirst/frc/team4572/robot/commands/LIDARCommand.java

* LIDARSubsystem.java: https://github.com/Barlow-Robotics/BarlowRobotics-2018-Code/blob/master/src/org/usfirst/frc/team4572/robot/subsystems/LIDARSubsystem.java