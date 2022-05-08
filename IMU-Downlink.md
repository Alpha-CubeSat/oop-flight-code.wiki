### Introduction

In general, IMU Downlink is a piece of code that manages a buffer consisting of IMU gyro data.  The buffer, which is called `imu_dlink`, provides gyro data content for the [IMU Report](https://github.com/Alpha-CubeSat/oop-flight-code/wiki/IMU-Downlink-Report-Flight-Code-End). The buffer is initialized inside the `imu` namespace of `sfr`. The buffer does not have a constant length. Instead, the gyro data will be continuously pushed into the buffer within a predefined time period. The buffer is a **deque** with type `uint8_t`. Whenever we need data from the buffer, we will pop the data from its back. 

### How flight code process IMU Downlink in each command cycle

1. In MainControlLoop.cpp, the `imu_downlink` object will be called on the `execute_on_time()` function to start executing the IMU downlink report monitor;
1. `IMUDownlink::execute()` in `IMUDownlink.cpp` will be called;
1. Inside the `IMUDownlink::execute()`, the IMU gyro data will be pushed into the `imu_dlink` buffer if `sfr::imu::sample_gyro` is  `true`. `sfr::imu::smaple_gyro` is a condition to indicate whether we should downlink gyro data to our buffer or not. 
1. To make `sfr::imu::sample_gyro` `true`, we need:
   * Either the current mode is mandatory burns or regular burns, which is indicated by `sfr::mission::current_mode == sfr::mission::mandatoryBurns || sfr::mission::current_mode == sfr::mission::regularBurns`. This is controlled by [mission modes](https://github.com/Alpha-CubeSat/oop-flight-code/wiki/Mission-Modes). 
   * Right after successful deployment **AND** before deploying for 1 minute, which is indicated by `sfr::mission::deployed == true` and `millis() - sfr::mission::time_deployed > 60 * constants::time::one_second`.
1. Before pushing the gyro data, we will:
   * First use the `get_value()` from `sfr::imu::gyro_x_value`/`sfr::imu::gyro_y_value`/`sfr::imu::gyro_z_value` SensorReading object to get gyro values in float type
   * Map the float imu value to a number between `sfr::imu::gyro_min` and `sfr::imu::gyro_max`. 
1. After that, we will push the mapped gyro values to our `sfr::imu::imu_dlink` buffer by the push_front function (this is a default function for deque in cpp).  
1. After deploying for 1 minute, we will stop pushing data to our `imu_dlink` buffer, indicated by setting the `sfr::imu::sample_gyro` to `false`. Also, we will set `sfr::imu::report_written` to `true` to indicate that we can start creating the IMU report fragments. 
