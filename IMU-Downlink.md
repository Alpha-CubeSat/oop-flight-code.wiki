### Introduction

In general, IMU Downlink is a piece of code that manages a buffer consisting of IMU gyro data.  The buffer, which is called `imu_dlink`, provides gyro data content for the [IMU Report](https://github.com/Alpha-CubeSat/oop-flight-code/wiki/IMU-Downlink-Report-Flight-Code-End). The buffer is initialized inside the `imu` namespace of `sfr`. The buffer does not have a constant length. Instead, the gyro data will be continuously pushed into the buffer within a predefined time period. The buffer is a **deque** with type `uint8_t`. Whenever we need data from the buffer, we will pop the data from its back. 

### How flight code process IMU Downlink Report in each command cycle