# Mission Mode Class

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

### Initialization
<table>
  <tbody>
    <tr>
      <th align="left">Mode</th>
      <th align="left">Description</th>
      <th align="left">RockBLOCK Status</th>
      <th align="left">ACS Mode</th>
      <th align="left">IMU Status</th>
      <th align="left">Exit Conditions</th>
    </tr>
    <tr>
      <td>Boot</td>
      <td align="left">The RockBLOCK may not be on during this time due to CubeSat's proximity to the ISS.</td>
      <td align="left">Sleep mode</td>
      <td align="left">Off</td>
      <td align="left">Off</td>
      <td>
        <ul>
          <li>Two hours have elapsed</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>Alive Signal</td>
      <td align="left">This mode allows us to communicate with the CubeSat at one time before the ACS is activated.</td>
      <td align="left">Downlink period of X minutes</td>
      <td align="left">Off</td>
      <td align="left">Off</td>
      <td>
        <ul>
          <li>X minutes have elapsed</li>
          <li>RockBLOCK downlink hard faults</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>Low Power Alive Signal</td>
      <td align="left">This mode allows us to communicate with the CubeSat at one time before the ACS is activated in a power saving state.</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td>
        <ul>
          <li>TODO</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

### Stabilization
<table>
  <tbody>
    <tr>
      <th align="left">Mode</th>
      <th align="left">Description</th>
      <th align="left">RockBLOCK Status</th>
      <th align="left">ACS Mode</th>
      <th align="left">IMU Status</th>
      <th align="left">Exit Conditions</th>
    </tr>
    <tr>
      <td>Detumble & Spin</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td>
        <ul>
          <li>TODO</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>Low Power Detumble & Spin</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td>
        <ul>
          <li>TODO</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

### Standby
<table>
  <tbody>
    <tr>
      <th align="left">Mode</th>
      <th align="left">Description</th>
      <th align="left">RockBLOCK Status</th>
      <th align="left">ACS Mode</th>
      <th align="left">IMU Status</th>
      <th align="left">Exit Conditions</th>
    </tr>
    <tr>
      <td>Normal</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td>
        <ul>
          <li>TODO</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>Transmit</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td>
        <ul>
          <li>TODO</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>Low Power</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td>
        <ul>
          <li>TODO</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

### Deployment
<table>
  <tbody>
    <tr>
      <th align="left">Mode</th>
      <th align="left">Description</th>
      <th align="left">RockBLOCK Status</th>
      <th align="left">ACS Mode</th>
      <th align="left">IMU Status</th>
      <th align="left">Exit Conditions</th>
    </tr>
    <tr>
      <td>Deployment Normal</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td>
        <ul>
          <li>TODO</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>Deployment Transmit</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td>
        <ul>
          <li>TODO</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>Deployment Low Power</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td>
        <ul>
          <li>TODO</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

### Armed
<table>
  <tbody>
    <tr>
      <th align="left">Mode</th>
      <th align="left">Description</th>
      <th align="left">RockBLOCK Status</th>
      <th align="left">ACS Mode</th>
      <th align="left">IMU Status</th>
      <th align="left">Exit Conditions</th>
    </tr>
    <tr>
      <td>Armed Normal</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td>
        <ul>
          <li>TODO</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>Armed Transmit</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td>
        <ul>
          <li>TODO</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>Armed Low Power</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td>
        <ul>
          <li>TODO</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

### In Sun
<table>
  <tbody>
    <tr>
      <th align="left">Mode</th>
      <th align="left">Description</th>
      <th align="left">RockBLOCK Status</th>
      <th align="left">ACS Mode</th>
      <th align="left">IMU Status</th>
      <th align="left">Exit Conditions</th>
    </tr>
    <tr>
      <td>In Sun Normal</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td>
        <ul>
          <li>TODO</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>In Sun Transmit</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td>
        <ul>
          <li>TODO</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>In Sun Low Power</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td>
        <ul>
          <li>TODO</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>In Sun Voltage Sensor Fault</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td>
        <ul>
          <li>TODO</li>
        </ul>
      </td>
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
      <th align="left">Exit Conditions</th>
    </tr>
    <tr>
      <td>Turn on Camera</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td>
        <ul>
          <li>TODO</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>Mandatory Burns</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td>
        <ul>
          <li>TODO</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>Regular Burns</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td>
        <ul>
          <li>TODO</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>Take Photo</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td align="left">TODO</td>
      <td>
        <ul>
          <li>TODO</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

## Diagram with entrance and exit conditions
![mission_modes-Page-3 drawio](https://user-images.githubusercontent.com/23509343/167176168-6bcbc75f-5628-488d-8ce1-911efd4cbce4.png)

## Outstanding Questions
* Should alive signal allow for multiple RockBLOCK hard faults?
* Should IMU be on during boot?
* How does the IMU determine the CubeSat is stable during Detumble & Spin?