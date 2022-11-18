## Introduction
The activation of the Optical Deployment Sensor (ODS) can be triggered by either one of two independent deployment sensors on the CubeSat: the button and the photoresistor. The digital button is the primary deployment sensor but if a threshold value of 200 (0-1023 range) is reached on the photoresistor, this is registered as a deployment event and the photo capture sequence is initiated. Both values are read from the sensors through their respective monitors, with a short delay between the button and photoresistor monitors. 

Before accepting either reading as evidence for a successful deployment, a validity check occurs, resulting in the following three states:
1. Both sensors are valid --> tripping either sensor will trigger photo capture
2. One sensor is invalid --> the sensor with invalid data is disregarded, and the other sensor becomes the primary deployment sensor
3. Both sensors are invalid --> in this case a photo is taken after a hardcoded delay

If a valid deployment reading is not detected by the end of both mandatory and regular burn modes, the photo capture attempt is aborted and the CubeSat returns to the Armed Transmit mission mode.

## **Diagram of camera activation logic**


![camera activation drawio (2)](https://user-images.githubusercontent.com/46331701/193477314-00ba317e-f78a-4f84-842d-4ef716b5d9c4.png)

## Deployment

### Burnwire Control Task

One attempt is equivalent to the following:
* burnwire 1 burns for 400 ms
* delay for 1 second
* burnwire 2 burns for 400 ms
* delay for 2 seconds



