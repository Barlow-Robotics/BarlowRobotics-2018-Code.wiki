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