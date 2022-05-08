## Rockblock Simulator Testing on flatsat
1. Make sure you are ESD-safe
1. Connect your computer to the flatsat with a cable 
1. Turn on the power for teensy
1. Make sure the environment is in the `env:simulator`:<br>
   <img width="649" alt="Screen Shot 2022-05-07 at 8 36 18 PM" src="https://user-images.githubusercontent.com/70693130/167276793-9d5c9ba8-41eb-4fe6-8c0a-d26a15499a82.png">

1. Upload the code to the teensy on the CubeSat by clicking the **“->”** symbol at the very bottom of your vscode:
   <img width="295" alt="Screen Shot 2022-05-07 at 7 25 35 PM" src="https://user-images.githubusercontent.com/70693130/167276749-4b8af9d6-e457-46fb-8afe-02550fe31dbc.png">
   * If you didn’t ever see a message which asks you to press reset button, but instead saw a message in your terminal like: <br>
     **Programming -----------------------------------------------------------** <br>
     Then you have uploaded successfully.
   * Otherwise, **Control + C** (either on Windows or on MacOS) to stop uploading and continue unscrew the flight screw to make sure you have turned on the CubeSat
1. Click on the **PlatformIO: Serial Monitor** icon to start monitor/testing:<br>
   <img width="180" alt="Screen Shot 2022-05-07 at 7 26 08 PM" src="https://user-images.githubusercontent.com/70693130/167276731-0aeecade-248f-4d4d-b12e-57deada7b15d.png">




## Testing on EDU

1. Make sure you are ESD-safe
1. Turn on the CubeSat: 
   * Unscrew the flight screw near the bottom of the CubeSat (this is on the side of the CubeSat, not on the bottom). Tutorial Video [here](https://drive.google.com/drive/u/0/folders/1JDcpxaenXvWm4sKCk75ih11eTTRuzLRT).  
   * Continue unscrew until you see the tiny orange flash near the bottom (you need to look through the gap parallel to the top of the bottom)
1. Connect CubeSat with your computer using a cable. 
1. Make sure the environment is in env:teensy35.
1. Upload the code to the teensy on the CubeSat by clicking the **“->”** symbol at the very bottom of your vscode (just like what you did for the test on flatsat)
   * If you didn’t ever see a message which asks you to press reset button, but instead saw a message in your terminal like: <br>
     **Programming -----------------------------------------------------------** <br>
     Then you have uploaded successfully.
   * Otherwise, **Control + C** (either on Windows or on MacOS) to stop uploading and continue unscrew the flight screw to make sure you have turned on the CubeSat
1. Put the CubeSat on the ESD-safe bag (a transparent backpack) and zip up
1. Bring both the computer and the cubesat to the 6th floor of Rhodes Hall
   * This is because we have a better signal on the higher floors. 
   * With your back to the elevator, you need to turn left until you see a gray door.
   * Open the door and enter and you will see a large glass stairwell.
   * Put the bag and computer on the gray platform near the glass.
   * Make sure the antenna is facing to the sky (you might need to lay down the bag)
1. Click on the `PlatformIO: Serial Monitor` icon to start monitor/testing


## Addition: 

For both testing, you may only want to print the message that is related to your own testing. What you need to do is to set a flag in the build_flags section of the `platformio.ini` file and format your print statements in the right way. In this way, the terminal will only show the prints within your flags, making your code more maintainable.  

### To set the flags right in your code: 
1. Go to the file that you want to add print statements
1. Add: 
   >     #ifdef FLAG_NAME <br>
   >     Serial.println(“whatever you want to print out”); <br>
   >     #endif
1. This is because:
   * println = print + \n
   * You can add as many print statements as you want between the `#ifdef FLAG_NAME` and `#endif`
   * The `FLAG_NAME` is what you want to indicate in the build_flags section of the `platformio.ini` file

### To manage the flags in the `platformio.ini`:
1. Go to `platformio.ini`
1. Go to your intended env section 
1. After the build_flags, add `-D FLAG_NAME`
1. You can add as many flag names as you want. In this way the terminal will show the print statements under multiple flags. 


The below example shows the scenario that I’m under the `env:simulator`, and I want to print my statements under both the flags `VERBOSE_IMUD` and `SIMULATOR`. The second screenshot shows how I set flags for my print statements inside the code for flag `VERBOSE`.  

   <img width="348" alt="Screen Shot 2022-05-07 at 8 03 12 PM" src="https://user-images.githubusercontent.com/70693130/167276719-f1b37b86-3ebb-4861-8b7e-07384f4d075e.png">

   <img width="570" alt="Screen Shot 2022-05-07 at 7 51 51 PM" src="https://user-images.githubusercontent.com/70693130/167276721-fc913ae2-c302-425e-ba4a-c83a8547aef7.png">





