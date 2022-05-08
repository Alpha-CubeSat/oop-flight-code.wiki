## Introduction 

The ground station is a collection of APIs, interfaces, and team-written processing code that serves as a bridge between iridium packets sent to/from the Alpha CubeSat and the front-end/back-end interfaces that make the bytes of data user-centric and understandable. The diagram below details different parts of the ground station and how they interact with each other.

## Front-end description 

### Control UI
The Control UI is a tool developed by the Alpha Software team members (current and former). It allows for uplinking commands to the CubeSat and changing values. A screenshot of this interface is shown below.

<img width="1792" alt="image" src="https://user-images.githubusercontent.com/59478413/167315242-6a7d0ac8-0681-4654-8423-7aeb5f392a5f.png">

### Kibana
The front end of the ground station has two main components. One is the Kibana dashboard which shows downlinked data from the Cubesat. This includes data such as plots of gyroscope values, the current mission mode, and battery voltage among other characteristics. The Kibana UI also allows for viewing raw data for reports in a JSON format. A screenshot of the current interface is shown below.

<img width="1754" alt="Screen Shot 2022-05-08 at 4 38 14 PM" src="https://user-images.githubusercontent.com/59478413/167314993-0ad3047c-541f-4371-b61a-91f61358082d.png">

## Backend-description 

### Ground Web Services
This part of the back-end unit has been developed by Alpha Software team members. It connects with the RockBlock API as well as Elasticsearch. The ground station code processes report as they are downlinked and first appear in the RockBlock portal. From there, once the stream of bits has been transformed into a more user-friendly format -- the code is pushed to the ElasticSearch database.

### Elasticsearch 

Elasticsearch is the database used to store report data that has been downlinked from the CubeSat. It connects to the Kibana dashboard leading to seamless updates whenever a new time range is selected.

## Report Formats
There are 3 main types of reports that the Ground Web Services part of the ground station currently processes. 
* Normal Report 
* IMU Downlink Report
* Camera Report

### Normal Report

The Normal report downlinks a variety of satellite-specific general data.

*Format for downlinked data.*

| Index              | Data                    | Min (if applicable) | Max (if applicable) |
| ------------------ | ----------------------- | ------------------- | ------------------- |
| 0                  | 253 (normel report flag)| N/A                 | N/A                 |
| 1                  | photoresistor covered   |                     |                     |
| 2                  | button pressed          |                     |                     |
| 3                  | mission mode            |                     |                     |
| 4                  | burn wire fire          |                     |                     |
| 5                  | burn wire arm           |                     |                     |
| 6                  | burn wire time          | 0                   | 60000               |
| 7                  | burn wire armed time    | 0                   | 86400000            |
| 8                  | burn wire mode          |                     |                     |
| 9                  | burn wire attempts      |                     | 10                  |
| 10                 | downlink period         | 1000                | 172800000           |
| 11                 | waiting message         |                     |                     |
| 12                 | waiting command         |                     |                     |
| 13                 | mag\_x                  | 0.0                 | 0.0                 |
| 14                 | mag\_y                  | 0.0                 | 0.0                 |
| 15                 | mag\_z                  | 0.0                 | 0.0                 |
| 16                 | gyro\_x                 | 0.0                 | 0.0                 |
| 17                 | gryo\_y                 | 0.0                 | 0.0                 |
| 18                 | gyro\_z                 | 0.0                 | 0.0                 |
| 19                 | temperature             |                     | 200                 |
| 20                 | temperature mode        |                     |                     |
| 21                 | solar current           |                     | 500                 |
| 22                 | in sun                  |                     |                     |
| 23                 | acs mode                |                     |                     |
| 24                 | voltage                 | 3                   | 5                   |
| 25                 | fault mode              |                     |                     |
| 26                 | mag\_x fault check      |                     |                     |
| 27                 | mag\_y fault check      |                     |                     |
| 28                 | mag\_z fault check      |                     |                     |
| 29                 | gyro\_x fault check     |                     |                     |
| 30                 | gyro\_y fault check     |                     |                     |
| 31                 | gyro\_z fault check     |                     |                     |
| 32                 | temp fault check        |                     |                     |
| 33                 | voltage fault check     |                     |                     |
| 34                 | solar fault check       |                     |                     |
| 35                 | take photo              |                     |                     |
| 36                 | camera powered          |                     |                     |
| ...                | opcodes of received commands|                     |                     |
| report.size() - 2  | 254 (end flag 1)        |                     |                     |
| report.size() - 2  | 255 (end flag 2)        |                     |                     |

### IMU Downlink Report

The IMU downlink report downlink a series of x, y, and z gyro values. These values help determine what the movement of the CubeSat is looking like in space and are a vital part of determining if the CubeSat is stable.

*Format for downlinked data.*

| Index              | Data                    | Min (if applicable) | Max (if applicable) |
| ------------------ | ----------------------- | ------------------- | ------------------- |
| 0                  | 253 (normel report flag)| N/A                 | N/A                 |
| 1                  | photoresistor covered   |                     |                     |
| 2                  | button pressed          |                     |                     |
| 3                  | mission mode            |                     |                     |
| 4                  | burn wire fire          |                     |                     |
| 5                  | burn wire arm           |                     |                     |
| 6                  | burn wire time          | 0                   | 60000               |
| 7                  | burn wire armed time    | 0                   | 86400000            |
| 8                  | burn wire mode          |                     |                     |
| 9                  | burn wire attempts      |                     | 10                  |
| 10                 | downlink period         | 1000                | 172800000           |
| 11                 | waiting message         |                     |                     |
| 12                 | waiting command         |                     |                     |
| 13                 | mag\_x                  | 0.0                 | 0.0                 |
| 14                 | mag\_y                  | 0.0                 | 0.0                 |
| 15                 | mag\_z                  | 0.0                 | 0.0                 |
| 16                 | gyro\_x                 | 0.0                 | 0.0                 |
| 17                 | gryo\_y                 | 0.0                 | 0.0                 |
| 18                 | gyro\_z                 | 0.0                 | 0.0                 |
| 19                 | temperature             |                     | 200                 |
| 20                 | temperature mode        |                     |                     |
| 21                 | solar current           |                     | 500                 |
| 22                 | in sun                  |                     |                     |
| 23                 | acs mode                |                     |                     |
| 24                 | voltage                 | 3                   | 5                   |
| 25                 | fault mode              |                     |                     |
| 26                 | mag\_x fault check      |                     |                     |
| 27                 | mag\_y fault check      |                     |                     |
| 28                 | mag\_z fault check      |                     |                     |
| 29                 | gyro\_x fault check     |                     |                     |
| 30                 | gyro\_y fault check     |                     |                     |
| 31                 | gyro\_z fault check     |                     |                     |
| 32                 | temp fault check        |                     |                     |
| 33                 | voltage fault check     |                     |                     |
| 34                 | solar fault check       |                     |                     |
| 35                 | take photo              |                     |                     |
| 36                 | camera powered          |                     |                     |
| ...                | opcodes of received commands|                     |                     |
| report.size() - 2  | 254 (end flag 1)        |                     |                     |
| report.size() - 2  | 255 (end flag 2)        |                     |                     |

### Camera Report

The Camera report downlinks image fragments. The Ground station then assembles these image fragments and creates a full image.

## Report Processing Framework 

Below is a diagram showing how reports are processed in the ground station backend. 

![Report Proceesing png](https://user-images.githubusercontent.com/59478413/167314070-19053c0b-dfda-453d-bbf1-6ec10d23d6b6.png)

## Description of Key Files

## Getting Started with the Ground Station 

## FAQs
 