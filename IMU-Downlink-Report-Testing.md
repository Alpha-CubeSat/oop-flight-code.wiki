### Rockblock Simulator Testing on flatsat
1. Make sure you are ESD-safe
1. Connect your computer to the flatsat with a cable 
1. Turn on the power for teensy
1. Make sure the environment is in the env:simulator:
1. Upload the code to the teensy on the CubeSat by clicking the “->” symbol at the very bottom of your vscode:
   * If you didn’t ever see a message which asks you to press reset button, but instead saw a message in your terminal like: <br>
     Programming ----------------------------------------------------------- <br>
     Then you have uploaded successfully.
   * Otherwise, Control + C (either on Windows or on MacOS) to stop uploading and continue unscrew the flight screw to make sure you have turned on the CubeSat
1. Click on the PlatformIO: Serial Monitor icon to start monitor/testing:




### Testing on EDU

1. Make sure you are ESD-safe
1. Turn on the CubeSat: 
   * Unscrew the flight screw near the bottom of the cubesat (this is on the side of the cubesat, not on the bottom). Tutorial Video [here](https://drive.google.com/drive/u/0/folders/1JDcpxaenXvWm4sKCk75ih11eTTRuzLRT).  
   * Continue unscrew until you see the tiny orange flash near the bottom (you need to look through the gap parallel to the top of the bottom)
1. Connect CubeSat with your computer using a cable. 
1. Make sure the environment is in env:teensy35.
1. Upload the code to the teensy on the CubeSat by clicking the “->” symbol at the very bottom of your vscode (just like what you did for the test on flatsat)
   * If you didn’t ever see a message which asks you to press reset button, but instead saw a message in your terminal like: <br>
     Programming ----------------------------------------------------------- <br>
     Then you have uploaded successfully.
   * Otherwise, Control + C (either on Windows or on MacOS) to stop uploading and continue unscrew the flight screw to make sure you have turned on the CubeSat
1. Put the CubeSat on the ESD-safe bag (a transparent backpack) and zip up
1. Bring both the computer and the cubesat to the 6th floor of Rhodes Hall
   * This is because we have a better signal on the higher floors. 
   * With your back to the elevator, you need to turn left until you see a gray door.
   * Open the door and enter and you will see a large glass stairwell.
   * Put the bag and computer on the gray platform near the glass.
   * Make sure the antenna is facing to the sky (you might need to lay down the bag)
1. Click on the PlatformIO: Serial Monitor icon to start monitor/testing


### Addition: 

For both testing, you may only want to print the message that is related to your own testing. What you need to do is to set a flag in the build_flags section of the platformio.ini file and format your print statements in the right way. In this way, the terminal will only show the prints within your flags, making your code more maintainable.  

To set the flags right in your code: 
1. Go to the file that you want to add print statements
1. Add: 
   >     #ifdef FLAG_NAME <br>
   >     Serial.println(“whatever you want to print out”); <br>
   >     #endif
1. This is because:
   * println = print + \n
   * You can add as many print statements as you want between the #ifdef FLAG_NAME and #endif
   * The FLAG_NAME is what you want to indicate in the build_flags section of the platformio.ini file







