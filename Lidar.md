This year we got the new LIDAR v3 sensor. It uses light to find the distance of an object.

## How we Programmed it

### History/Troubleshooting
At first we tried to use a method of getting data from the MXP pinout on the roboRIO. This was very difficult and we could never get it to send any input than 0. 
   1. They way we wired it up at first was having the LIDAR being powered with the VRM(Voltage regulator Module). This didn't work. We then went to using the MXP connector to power it using `pins 1 and 2`. This was incorrect and we shoud have caught it sooner with the datasheet for the RoboRIO MXP connector: http://www.ni.com/pdf/manuals/374474a.pdf#page=8. We then switched to `pins 1 and 6`. **This is where it get interesting...**

   2. Don't ask us how, but for some reason after changing this we would get a reading from the LIDAR that was not 0 but instead 1285. We still don't know the significance of this number but this is the only number that we got. Keep in mind that we were still using the MXP/I2C connector(`pins 34 and 32`).