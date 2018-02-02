# Coding
In order to program the Limelight, we made use of the NetworkTable class in wpilib. In a network table, there are a set of changing variables, which can be accessed with getter methods. For more information about these variables, go to the [Limelight documentation](http://docs.limelightvision.io/en/latest/).

### Vars (and their getters)
NetworkTable table;
```Java
	//Create variables
	double targetD; //
	boolean hasTarget;
	double xOffset;
	double yOffset;
	double area;
	double skew;
	double LEDMode;
	double camMode;
	double pipeline;

public boolean getHasTarget() {
		targetD = table.getEntry("tv").getDouble(0); 
		if(targetD == 0) {
			hasTarget = false;
		}else if(targetD == 1) {
			hasTarget = true;
		}
		return hasTarget;
	}
	
	// Horizontal Offset From Crosshair To Target (-27 degrees to 27 degrees)
	public double getXOffset() {
		xOffset = table.getEntry("tx").getDouble(0);
		return xOffset;
	}
	
	//Vertical Offset From Crosshair To Target (-20.5 degrees to 20.5 degrees)
	public double getYOffset() {
		yOffset = table.getEntry("ty").getDouble(0);
		return yOffset;
	}
	
	//Target Area (0% of image to 100% of image)
	public double getArea() {
		area = table.getEntry("ta").getDouble(0);
		return area;
	}
	
	//Skew or rotation (-90 degrees to 0 degrees)
	public double getSkew() {
		skew = table.getEntry("ts").getDouble(0);
		return skew;
	}

	//Limelight LED state
	public double getLEDMode() {
		LEDMode = table.getEntry("ledMode").getDouble(1);
		return LEDMode;
	}
	
	//Limelight Camera state
	public double getCamMode() {
		camMode = table.getEntry("camMode").getDouble(0);
		return camMode;
	}
	
	//get current pipeline that is being used
	public double getPipeline() {
		pipeline = table.getEntry("pipeline").getDouble(0);
		return pipeline;
	}
```
### Controlling The Limelight
In order to change certain variables of the limelight, you must make a setter method and modify the CURRENT network table. For example: 
```Java
public void switchCamera() {
		if(getCamMode() == 0) {
			table.getEntry("camMode").setDouble(1);
		}else if(getCamMode() == 1) {
			table.getEntry("camMode").setDouble(0);
		}
```
### Configuring and Accessing Limelight
To configure your limelight, connect to your radio (with your limelight plugged in) and open the link "[limelight.local:5801](limelight.local:5801)". Go to "networking" tab and input team number. SET IP ADDRESS TO STATIC! If you wish to modify the camera's filter, go to "Targeting" and modify parameters there. 
For more in depth instructions on setting up your limelight: 
[http://docs.limelightvision.io/en/latest/getting_started.html#networking](http://docs.limelightvision.io/en/latest/getting_started.html#networking)

For more in depth instructions on modifying limelight vision:
[http://docs.limelightvision.io/en/latest/vision_pipeline_tuning.html](http://docs.limelightvision.io/en/latest/vision_pipeline_tuning.html)

# Wiring
Connect positive weildmuller port to a smaller wargo port on the PDP. Do the same with the negative. Then connect a 20A fuse for the wargo port, and plug an ethernet from the port on the limelight to the 18-24v POE ethernet on the radio. 
![](https://lh4.googleusercontent.com/JIcn-7gRH_DUdmXseFaxs3uKstOlwGnD78dqwjocAhKuUJDkI9ne4RZ-xJkYx_59ytjsr7D6OtB9P0mdeMdK=w3200-h1472-rw)

# Important Links:
Limelight Documentation: http://docs.limelightvision.io/en/latest/

Limelight (Configuration): limelight.local:5801

Limelight (Stream): limelight.local:5800