# Commands
* Refactor SFR to include SFRField class for easily accessible min and max values
* Include command to disable RockBLOCK
* Generate commands to change all values in the SFR
* Validate commands (compare against valid commands and add valid IMU and Camera Fragment request commands as they are generated)

# Sensor Values
* Trigger fault (set invalid) if a sensor value is out of range 
* Out of range checks should use averaged values
* Setting sensor reading to isValid should clear averaged buffer

# Testing 
## Flatsat Test
* Use Arduino IDE or Putty to send commands using the RockBLOCK simulator
    ** Command Sequence:
    1. Deployment
    2. Armed
    3. Fire
* Ensure the Burnwire is hot when expected 
* Ensure camera takes photo and starts "downlinking" via the RockBLOCK simulator
* Ensure that IMU report starts "downlinking" via the RockBLOCK simulator
* Check that image on SD card matches what is printed out to the serial monitor

## EDU Test
* Place folded light sail in EDU and tie door shut with string
* Place EDU outside in view of sky
* Use ground station to send the 3 relevant commands listed above
* Attempt to downlink complete image and IMU report
