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
| report.size() - 1  | 255 (end flag 2)        |                     |                     |

### IMU Downlink Report

The IMU downlink report downlink a series of x, y, and z gyro values. These values help determine what the movement of the CubeSat is looking like in space and are a vital part of determining if the CubeSat is stable. There are 22 cycles of x, y, z, gyro values. Read further [here.](https://github.com/Alpha-CubeSat/oop-flight-code/wiki/RockBLOCK-Reports#imu-report)

*Format for downlinked data.*

| Index              | Data                    |
| ------------------ | ----------------------- |
| 0                  | 24 (flag in decimal)    | 
| 2                  | fragment number         |        
| 4                  | x-gyro value          |                  
| 6                  | y-gyro value            |                    
| 8                  | z-gyro value          |              
| 10                  | x-gyro value          |      
| 12                  | y-gyro value          | 
| 14                  | z-gyro value    | 
| ...                  |                   |      
| 130                  | x-gyro value             |       
| 132                 | y-gyro value       |          
| 134                 | z-gyro value          | 


### Camera Report

The Camera report downlinks image fragments. The Ground station then assembles these image fragments and creates a full image.

*Format for downlinked data.*

| Index              | Data                    | 
| ------------------ | ----------------------- | 
| 0                  | 42 (flag in decimal).   |
| 1                  | Image Serial Number     |
| 2-5                | Fragment Number         |
| 6-report.size()-1. | Fragment Content        |

## Running the Ground Station 
*Steps below are adapted from the original documentation by Eric Zhang* <br>
The ground station code is run on a DigitalOcean server. To run the ground station back end code follow the following steps. 

1. Make sure the ground station repository is cloned on your device
2. Run the following command to access the DigitalOcean droplet: `ssh: root@xx-xxxx-xxxx`
3. When prompted, enter the password
4. Complete steps 1 through 3 in two separate terminals

In terminal #1 complete the following to run the backend <br>
5. `cd ~/Alpha-Cubesat-Ground-Station/cubesat-backend/target` <br>
6. `java -jar cubesat.jar` <br>

In terminal #2 complete the following to run the frontend <br>
7. `cd ~/Alpha-Cubesat-Ground-Station/control-frontend/target` <br>
8. `java -jar cubesat-control.jar` <br>

Once the .jar files are running type in the urls for the Kibana UI and Control UI in the browser to access them.

## How to Update the DigitalOcean Droplet
Every time the ground station code is changed and pushed to GitHub, the droplet must be updated to run code with the new changes. The process of updating the code in the droplet and creating new jar files is outlined below. <br>
*Adapted from the original documentation written by Eric Zhang* <br> 

1. Push updated code to the private Gound Station GitHub repository
2. `cd ~/Alpha-Cubesat-Ground-Station`
3. `git pull` You will be prompted to enter your GitHub credentials. In the password section, if you get Authentication errors use a Personal Access Token instead of your GitHub password. 

Now we want to stop running the previous jar files that may have been running. <br> 
5. `ps -ef | grep java`<br> 
6. `sudo kill -9 <pid for frontend>`<br> 
7. `sudo kill -9 <pid for backend>` <br> 

Now we compile the new backend code <br> 
8. `cd ~/Alpha-Cubesat-Ground-Station/cubesat-backend` <br> 
9. `lein do clean, ring uberjar` (this may take a while) <br> 
10. `cp config.edn ~/Alpha-Cubesat-Ground-Station/cubesat-backend/target` <br> 
11. `cp users-example.edn ~/Alpha-Cubesat-Ground-Station/cubesat-backend/target` <br> 

Now we compile the new frontend code <br> 
12. `cd ~/Alpha-Cubesat-Ground-Station/control-frontend` <br> 
13. `lein prod` <br> 

Finally, we want to make sure Kibana and Elasticsearch services are running. <br> 
14. Check Kibana with `service kibana status` and restart if needed with `service restart kibana` <br> 
15. Check Elasticsearch with `service elasticsearch status` and restart if needed with `service restart elasticsearch` <br> 

## How to run the Test Suite

The current testing file in the CubeSat back end is called `test2.clj`. There are examples of "sample reports" written in the file. To run the file complete the following tasks

1. Make sure you are connected to the Digital Ocean Droplet with the correct credentials.
2. Cd into the following directory `Alpha-Cubesat-Ground-Station/cubesat-backend/src/cubesat_clj`
3. Run following command `lein repl`
4. A line should pop up with the following text `cubesat-clj.test2=>`. Type in (-main) next to the ">" character and press enter to run the tests. 

The backend has logging implemented so it will print out the names of the functions (detailed flowchart above) as they are executed. The output data should appear in the "discover" section of Elastic Search. An example output with Ground Station logging is shown below: 

<img width="1418" alt="Screen Shot 2022-05-08 at 2 47 27 PM" src="https://user-images.githubusercontent.com/59478413/167316050-6e32f5d4-92c6-4178-8b50-aff04608e677.png">
 