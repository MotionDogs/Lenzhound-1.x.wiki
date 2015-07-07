We discussed over lunch the other day whether the EEPROM could handle as many writes as may be necessary to be storing the calibration data.  Here are some findings:

The rating on the chip is for 100,000 write cycles, not 10,000.  
http://hackaday.com/2011/05/16/destroying-an-arduinos-eeprom/

I haven't done a thorough analysis of the recent code changes, but it looks like calibration vals are stored only when actually doing a calibration (not on every power up), and once on a subsequent power up to adjust the calibration range limit to rest at 0.  I think we were concerned they were getting written on every power cycle needlessly, but it doesn't appear to be so.

If we wanted to save a position when powering down there are some ideas for that but they seem to boil down to what I mentioned at lunch, that you need a capacitor on there to hold enough charge to keep the processor running long enough to store the values.  
http://forum.arduino.cc/index.php?topic=71057.0  
http://electronics.stackexchange.com/questions/103542/detect-arduino-power-failure-and-save-data