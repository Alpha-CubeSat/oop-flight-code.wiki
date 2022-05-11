# Introduction
The Normal report downlinks a variety of satellite-specific general data. The specific values and data points from the sensors and Rockblok can be found in the table below.

# Normal Report Structure
*Format for downlinked data.*

| Index              | Data                    | Min (if applicable) | Max (if applicable) |
| ------------------ | ----------------------- | ------------------- | ------------------- |
| 0                  | 99 (normel report flag) | N/A                 | N/A                 |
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
| 19                 | light val               |                     |                     |
| 20                 | temperature             |                     | 200                 |
| 21                 | solar current           |                     | 500                 |
| 22                 | in sun                  |                     |                     |
| 23                 | acs mode                |                     |                     |
| 24                 | voltage                 | 3                   | 5                   |
| 25                 | fault mode              |                     |                     |
| 26                 | fault1                  |                     |                     |
| 27                 | fault2                  |                     |                     |
| 28                 | fault3                  |                     |                     |
| 29                 | take photo              |                     |                     |
| 30                 | camera powered          |                     |                     |
| ...                | opcodes of received commands|                     |                     |
| report.size() - 2  | 254 (end flag 1)        |                     |                     |
| report.size() - 2  | 255 (end flag 2)        |                     |                     |

# Flight Code Processing
In `MainControlLoop.cpp`, `normal_report_monitor.execute_on_time()` will be called every cycle. This will generate the report to be downlinked by filling in the `sfr::rockblock::normal_report`. Specifically, the function will first obtain the data necessary for generating the normal report. It will then continuously push the relevant information onto the `sfr::rockblock::normal_report` queue. It will then append the list of opcodes of received uplink commands, which is stored in `NormalReportMonitor::commands_received`, to the normal report. Finally, it will append the two end-of-downlink flags to the report. When the logic in [RockBlockReport Monitor](https://github.com/Alpha-CubeSat/oop-flight-code/wiki/Rockblock-Report-Monitor) determines that it is time for a normal report to be downlinked, the generated report will be downlinked to the ground.

# Acknowledgement of Received Commands
Opcodes of received commands will be added to the normal report to help team members understand what the satellite has received. It will contain at most 15 commands since the last downlink, with each command's opcode taking two bytes. The positions of these opcodes could be found in the table above.