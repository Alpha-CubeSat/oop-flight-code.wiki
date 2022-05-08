### Introduction
A whole IMU report consists of multiple IMU fragments(number varies). We need multiple downlinks to downlink each IMU report fragment (70 Bytes each with every byte represented in Hex). The IMU report fragments will be downlinked after we successfully downlinked the gyro data(gyro-x, gyro-y, gyro-z) to the [IMU Downlink buffer(imu_dlink buffer)](https://github.com/Alpha-CubeSat/oop-flight-code/wiki/IMU-Downlink). We downlink one fragment every command cycle and stop downlinking until the buffer(`imu_dlink` buffer) that we popped data from becomes empty. We didn’t expect the number of fragments to exceed the maximum capacity we set for it given we won’t downlink too much data, but we’ve taken care of this situation. 

### IMU Downlink Report Fragment Structure 
Priority: 1 (for details please refer to [Rockblock Report Monitor](https://github.com/Alpha-CubeSat/oop-flight-code/wiki/Rockblock-Report-Monitor)) <br>
Sent: 70 Bytes (140 digits) <br>
Report ID: 18 (in Hex, 1 Byte) <br>
Fragment Number: starting from 00 (in Hex, 1 Byte) <br>
Cycle the following  content: 
* Gyro-x value (in Hex, 1 Byte)
* Gyro-y value (in Hex, 1 Byte)
* Gyro-z value (in Hex, 1 Byte) 
22 complete cycles with 2 digits left over at the end <br>
No endmark right now(if yes, expect to be FD in Hex, 1 Byte) <br>
Example: <br>
Given that we have 70 bytes, the report ID is 18, the fragment id is 00, the gyro-x value, gyro-y, and gyro-z values are all 7F, this report fragment should look like:
`58007F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F7F`

### How flight code process IMU Downlink Report in each command cycle
1. `In MainControlLoop.cpp`, the `imudownlink_report_monitor` object will be called on the `execute_on_time()` function to start executing the IMU downlink report monitor;
1. `IMUDownlinkReportMonitor::execute()` in `IMUDownlinkReportMonitor.cpp` will be called;
1. The IMU report fragment will be downlinked if both `sfr::imu::report_downlinked` and `sfr::imu::report_written` are both true;
   * To make `sfr::imu::report_downlinked` `true`, we need `sfr::rockblock::downlink_report_type` be equal to `report_type::imu_report` in `RockblockControlTask::dispatch_process_mt_status()` function, so that the we know it’s time to downlink the IMU report;
   * To make  `sfr::imu::report_written` be `true`, we need to have IMU data be downlinked to the `imu_dlink` buffer for 60 seconds after successful deployment, which is indicated inside the `IMUDownlink::execute()` function;
1. Inside the `IMUDownlinkReportMonitor::execute()`, function `create_imu_downlink_report(int fragment_number)` will be called to create one IMU downlink report fragment from the `imu_dlink` buffer
   * Inside the `create_imu_downlink_report(int fragment_number)` function, we first push the IMU report ID to the `sfr::rockblock::imu_report`. The number will be pushed in decimal because it will be later convert to Hex in ground station side;
   * Then we will push the fragment number to the `sfr::rockblock::imu_report`;
   * Then we will push the gyro-x, gyro-y, gyro-z values in order to the `sfr::rockblock::imu_report`; 
   * The gyro values will be popped out from the `imu_dlink` buffer as well; 
   * We will have 22 complete cycles with 2 digits left over at the end;
1. After successfully creation of one report fragment, `sfr::imu::report_ready` will become true to indicate successful downlinking; 
1. `report_downlinked` will be set to `false` for the next downlink cycle;
1. Outside the function `create_imu_downlink_report(int fragment_number)`, `sfr::imu::fragment_number` will be increased for the next fragment downlink;
1. We will continue downlinking the IMU report fragment until: the `imu_dlink` buffer is empty, indicated by `sfr::imu::imu_dlink.size() == 0`; OR  the current fragment number is greater than the maximum number of fragments we could have, indicated by `sfr::imu::fragment_number >= sfr::imu::max_fragments`:
   * In the first case, if `sfr::imu::imu_dlink.size()` is 0, the `imu_downlink` buffer is empty and all fragments have been downlinked. Then `sfr::imu::report_ready` will be set to false so that in the `RockblockReportMonitor::schedule_report()` function so that the main control logic knows it’s not the time to downlink the IMU report;
   * In the second case, if `sfr::imu::fragment_number` is greater or reaches `sfr::imu::max_fragments`, we have reached the maximum capacity we could have for the fragments. Then `sfr::imu::report_ready` will be set to false so that in the `RockblockReportMonitor::schedule_report()` function so that the main control logic knows it’s not the time to downlink the IMU report. And `sfr::imu::fragment_number` will be reset to 0.

### Testing
Refer to [IMU Downlink Report Testing](https://github.com/Alpha-CubeSat/oop-flight-code/wiki/IMU-Downlink-Report-Testing)
