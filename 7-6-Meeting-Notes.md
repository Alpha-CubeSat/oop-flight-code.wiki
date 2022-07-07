* Changing the current mission mode in the SFR
    * Deployment Command
    * Armed Command
    * Fire Command

* Take a photo
    * turn_on TRUE
    * take_photo TRUE

Transition to low-power modes should turn off the camera

Does camera spike impact averaged voltage reading for transition to low power mode

Fault mode flag allows us to ignore all out-of-bounds errors

Fault monitor should be fixed to use averaged sensor readings

set valid in sensor reading class should clear averaged buffer

all received commands are included in normal report

get rid of ints

custom sfr type 
operator overriding

automatic type promotion
call override (treat class as function)

SensorReading

isValid() method that checks sfrValue.min and sfrValue.max



int SFRValue.set()
{
check 
}
return -1 if not set



