## Introduction

The Rockblock Report Monitor is responsible for switching between the three types of Rockblock downlink report types: ```normal_report```, ```camera_report```, and ```imu_report```. The definition and implementation for the Rockblock Report Monitor lives in ```RockblockReportMonitor.cpp``` and ```RockblockReportMonitor.hpp```. The ```execute()``` method is called every main control loop cycle.  

## Documentation

```void schedule_report()``` 
- Switches the current report type based on current state of ```sfr::imu::imu_dlink_report_ready```, the current time, ```sfr::rockblock::last_downlink```, and ```sfr::camera::report_ready == true```.
- The IMU report has the highest precedence, followed by the normal report, and the camera report.

```void execute()``` 
- Executes the scheduling report logic and updates the report type. 

## New version to be implemented as of 6/7/2022
* Low power modes only allow normal reports
* All other modes alternate between the 3 kinds of reports (no priority)
    * Camera reports and IMU reports should only be downlinked if they are "ready". If one report is "ready" but another is not, the one that is "ready" should be downlinked
    * For example, if neither the imu report nor the camera reports are "ready" the normal report should be downlinked without waiting for them to be "ready"