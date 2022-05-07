## Class Contents

### `virtual void transition_to()`
* Sets all relevant settings in the SFR. Optionally sets the start time of the mode

### `virtual void dispatch()`
* Checks exit conditions

### `float start_time`
### `void set_start_time(float new_start_time)`
* Stores when the mission mode started

### `virtual int get_id()`
* Returns numerical representation of mode for comparisons

### `virtual mode_type get_type()`
* Returns either NORMAL, TRANSMIT, LP, or OTHER

# Mission Mode State Machine

## Description of settings

### Exchange between Low Power and Non-Low Power Modes
* If currently in an Low Power mode, exit is the voltage sensor readings are valid and greater than 3.9V
* If currently in a Non-Low Power Mode, exit if voltage sensor readings are invalid OR voltage sensor readings are invalid and below 3.75V

### Exchange between ACS and Non-ACS modes
* If currently in an ACS mode, exit if the ACS mode max time has been reached
* If currently in non ACS mode, exit if the orbit time minus the ACS mode max time has been reached

For example, if the orbit period is 100 minutes and the ACS mode max time is 5 minutes, exit the ACS mode after 5 minutes and the non ACS mode after 55 minutes. 

### Initialization

**Exit conditions for Boot:**
* Two hours have elapsed

**Exit conditions for Alive Signal and Low Power Alive Signal:**
* X minutes have elapsed in Alive Signal and/or Low Power Alive Signal
* RockBLOCK downlink hard faults
<table>
  <tbody>
    <tr>
      <th align="left">Mode</th>
      <th align="left">Description</th>
      <th align="left">RockBLOCK Status</th>
      <th align="left">ACS Mode</th>
      <th align="left">IMU Status</th>
    </tr>
    <tr>
      <td>Boot</td>
      <td align="left">The RockBLOCK may not be on during this time due to CubeSat's proximity to the ISS.</td>
      <td align="left">Sleep mode</td>
      <td align="left">Off</td>
      <td align="left">Off</td>
    </tr>
    <tr>
      <td>Alive Signal</td>
      <td align="left">This mode allows us to communicate with the CubeSat at one time before the ACS is activated.</td>
      <td align="left">Downlink period of X minutes</td>
      <td align="left">Off</td>
      <td align="left">Off</td>
    </tr>
    <tr>
      <td>Low Power Alive Signal</td>
      <td align="left">This is the power saving version of Alive Signal.</td>
      <td align="left">Downlink period of X minutes</td>
      <td align="left">Off</td>
      <td align="left">Off</td>
    </tr>
  </tbody>
</table>

### Stabilization
**Stabilization phase exit conditions:**
* IMU values determine that the CubeSat is stable
* X minutes have elapsed in the Stabilization phase
<table>
  <tbody>
    <tr>
      <th align="left">Mode</th>
      <th align="left">Description</th>
      <th align="left">RockBLOCK Status</th>
      <th align="left">ACS Mode</th>
      <th align="left">IMU Status</th>
    </tr>
    <tr>
      <td>Detumble & Spin</td>
      <td align="left">This mode gives an opportunity for spin stabilization at the beginning of the mission.</td>
      <td align="left">Off</td>
      <td align="left">Detumble & Spin</td>
      <td align="left">On</td>
    </tr>
    <tr>
      <td>Low Power Detumble & Spin</td>
      <td align="left">This is the power saving version of Detumble & Spin.</td>
      <td align="left">Off</td>
      <td align="left">Off</td>
      <td align="left">Off</td>
    </tr>
  </tbody>
</table>

### Standby

**Standby phase exit conditions:**
* Deployment command received
* X minutes have elapsed in the Standby phase

<table>
  <tbody>
    <tr>
      <th align="left">Mode</th>
      <th align="left">Description</th>
      <th align="left">RockBLOCK Status</th>
      <th align="left">ACS Mode</th>
      <th align="left">IMU Status</th>
    </tr>
    <tr>
      <td>Normal</td>
      <td align="left">The CubeSat performs </td>
      <td align="left">Sleep mode</td>
      <td align="left">Pointing or Simple</td>
      <td align="left">On</td>
    </tr>
    <tr>
      <td>Transmit</td>
      <td align="left">TODO</td>
      <td align="left">Downlink period of X minutes</td>
      <td align="left">Off</td>
      <td align="left">Off</td>
    </tr>
    <tr>
      <td>Low Power</td>
      <td align="left">TODO</td>
      <td align="left">Downlink period of X minutes</td>
      <td align="left">Off</td>
      <td align="left">Off</td>
    </tr>
  </tbody>
</table>

### Deployment

**Deployment phase exit conditions:**
* Armed command received
* X minutes have elapsed in the Deployment phase

<table>
  <tbody>
    <tr>
      <th align="left">Mode</th>
      <th align="left">Description</th>
      <th align="left">RockBLOCK Status</th>
      <th align="left">ACS Mode</th>
      <th align="left">IMU Status</th>
    </tr>
    <tr>
      <td>Deployment Normal</td>
      <td align="left">TODO</td>
      <td align="left">Sleep mode</td>
      <td align="left">Pointing or Simple</td>
      <td align="left">On</td>
    </tr>
    <tr>
      <td>Deployment Transmit</td>
      <td align="left">TODO</td>
      <td align="left">Downlink period of X minutes</td>
      <td align="left">Off</td>
      <td align="left">Off</td>
    </tr>
    <tr>
      <td>Deployment Low Power</td>
      <td align="left">TODO</td>
      <td align="left">Downlink period of X minutes</td>
      <td align="left">Off</td>
      <td align="left">Off</td>
    </tr>
  </tbody>
</table>

### Armed

**Armed phase exit conditions:**
* Fire command received
* X minutes have elapsed in the Armed phase

<table>
  <tbody>
    <tr>
      <th align="left">Mode</th>
      <th align="left">Description</th>
      <th align="left">RockBLOCK Status</th>
      <th align="left">ACS Mode</th>
      <th align="left">IMU Status</th>
    </tr>
    <tr>
      <td>Armed Normal</td>
      <td align="left">TODO</td>
      <td align="left">Sleep Mode</td>
      <td align="left">Pointing or Simple</td>
      <td align="left">On</td>
    </tr>
    <tr>
      <td>Armed Transmit</td>
      <td align="left">TODO</td>
      <td align="left">Downlink period of X minutes</td>
      <td align="left">Off</td>
      <td align="left">Off</td>
    </tr>
    <tr>
      <td>Armed Low Power</td>
      <td align="left">TODO</td>
      <td align="left">Downlink period of X minutes</td>
      <td align="left">Off</td>
      <td align="left">Off</td>
    </tr>
  </tbody>
</table>

### In Sun

**In Sun phase exit conditions:**
* Temperature sensor readings are valid and the temperature determines the CubeSat is in sun
* Temperature sensor readings are invalid, current sensor readings are valid and current determines the CubeSat is in sun
* Temperature sensor readings are invalid and temperature sensor readings are invalid
* X minutes have elapsed in the Armed phase

<table>
  <tbody>
    <tr>
      <th align="left">Mode</th>
      <th align="left">Description</th>
      <th align="left">RockBLOCK Status</th>
      <th align="left">ACS Mode</th>
      <th align="left">IMU Status</th>
    </tr>
    <tr>
      <td>In Sun Normal</td>
      <td align="left">TODO</td>
      <td align="left">Sleep mode</td>
      <td align="left">Pointing or Simple</td>
      <td align="left">On</td>
    </tr>
    <tr>
      <td>In Sun Transmit</td>
      <td align="left">TODO</td>
      <td align="left">Downlink period of X minutes</td>
      <td align="left">Off</td>
      <td align="left">Off</td>
    </tr>
    <tr>
      <td>In Sun Low Power</td>
      <td align="left">TODO</td>
      <td align="left">Downlink period of X minutes</td>
      <td align="left">Off</td>
      <td align="left">Off</td>
    </tr>
    <tr>
      <td>In Sun Voltage Sensor Fault</td>
      <td align="left">TODO</td>
      <td align="left">Downlink period of X minutes</td>
      <td align="left">Off</td>
      <td align="left">Off</td>
    </tr>
  </tbody>
</table>

### Firing

<table>
  <tbody>
    <tr>
      <th align="left">Mode</th>
      <th align="left">Description</th>
      <th align="left">RockBLOCK Status</th>
      <th align="left">ACS Mode</th>
      <th align="left">IMU Status</th>
    </tr>
    <tr>
      <td>Turn on Camera</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td align="left">Off</td>
      <td align="left">Off</td>
    </tr>
    <tr>
      <td>Mandatory Burns</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td align="left">Off</td>
      <td align="left">Off</td>
    </tr>
    <tr>
      <td>Regular Burns</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td align="left">Off</td>
      <td align="left">Off</td>
    </tr>
    <tr>
      <td>Take Photo</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td align="left">Off</td>
      <td align="left">Off</td>
    </tr>
  </tbody>
</table>

## Diagram with entrance and exit conditions

**Fix diagram to show transitions between each version of each mode rather than default mode**

![mission_modes-Page-3 drawio](https://user-images.githubusercontent.com/23509343/167176168-6bcbc75f-5628-488d-8ce1-911efd4cbce4.png)

## Outstanding Questions
* Should alive signal allow for multiple RockBLOCK hard faults?
* Should IMU be on during boot?
* How does the IMU determine the CubeSat is stable during Detumble & Spin? Could ACS still be on but just in a different mode like pointing?
* What are all of the downlink period/timeouts?
* How do timeouts for phases work?
* If IMU is in invalid state in detumble and spin do we just keep attempting reinitialization until the phase times out? How does that work with the power budget
* Should we always ignore the photoresistor?
* If temperature sensor readings are invalid and current sensor readings are invalid should we really proceed straight from in sun? 