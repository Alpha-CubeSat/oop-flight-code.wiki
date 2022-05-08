## Introduction 

The ground station is a collection of APIs, interfaces, and team-written processing code that serves as a bridge between iridium packets sent to/from the Alpha CubeSat and the front-end/back-end interfaces that make the bytes of data user-centric and understandable. The diagram below details different parts of the ground station and how they interact with each other.

<img width="1304" alt="Screen Shot 2022-05-08 at 4 14 37 PM" src="https://user-images.githubusercontent.com/59478413/167318448-7047fb1b-9a27-45ba-a78a-68d5b92d1052.png">

Orginal creator of diagram: Maxwell Anderson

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

## Report Processing Framework 

Below is a diagram showing how reports are processed in the ground station backend. 

![Report Proceesing png](https://user-images.githubusercontent.com/59478413/167314070-19053c0b-dfda-453d-bbf1-6ec10d23d6b6.png)

## Report Formats
There are 3 main types of reports that the Ground Web Services part of the ground station currently processes. 
* Normal Report 
* IMU Downlink Report
* Camera Report

### Normal Report

The Normal report downlinks a variety of satellite-specific general data.

*Format for downlinked data.*

[Normal Report Format](https://github.com/Alpha-CubeSat/oop-flight-code/wiki/Normal-Report#normal-report-structure)

### Camera Report

The Camera report downlinks image fragments. The Ground station then assembles these image fragments and creates a full image.

*Format for downlinked data.*

| Index              | Data                    | 
| ------------------ | ----------------------- | 
| 0                  | 42 (flag in decimal).   |
| 1                  | Image Serial Number     |
| 2-5                | Fragment Number         |
| 6-report.size()-1. | Fragment Content        |

## How to run the Test Suite

The current testing file in the CubeSat back end is called `test2.clj`. There are examples of "sample reports" written in the file. To run the file complete the following tasks

1. Make sure you are connected to the Digital Ocean Droplet with the correct credentials.
2. Cd into the following directory `Alpha-Cubesat-Ground-Station/cubesat-backend/src/cubesat_clj`
3. Run following command `lein repl`
4. A line should pop up with the following text `cubesat-clj.test2=>`. Type in (-main) next to the ">" character and press enter to run the tests. 

The backend has logging implemented so it will print out the names of the functions (detailed flowchart above) as they are executed. The output data should appear in the "discover" section of Elastic Search. An example output with Ground Station logging is shown below: 

<img width="1418" alt="Screen Shot 2022-05-08 at 2 47 27 PM" src="https://user-images.githubusercontent.com/59478413/167316050-6e32f5d4-92c6-4178-8b50-aff04608e677.png">

## Getting Started with the Ground Station 

## FAQs
 