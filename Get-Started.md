# Getting started

## Download
[Mosquitto (MQTT)](https://mosquitto.org/download/)

[Android studio](https://developer.android.com/studio)

[SMCE](https://github.com/ItJustWorksTM/smce-gd/releases)

## Install
to install follow the guide according to your operating system 

[Install Mosquitto](https://mosquitto.org/download/)

[Install Android Studio](https://developer.android.com/studio/install)

[Install SMCE](https://github.com/ItJustWorksTM/smce-gd) 



## GUIDE
First, clone the [Group-17](https://github.com/DIT113-V22/group-17) GitHub repository to your computer.


## SMCE
- Once downloaded, start the SMCE-Godot application and press “Start Fresh” then  press“+” to add a new sketch.
- Open the file smarcar.ino file found at `group-17/arduino/smartcar/smartcar.ino` and select the sketch.
- Compile the arduino file and press “Start”

## SMCE Mod
- Take the downloaded Emulated_mods.zip file and paste it in the mods folder using in the path respective to your operating system.

   Windows: %APPDATA%\Godot\app_userdata\SMCE

   MacOS: ~/Library/Application Support/Godot/SMCE

   Linux: ~/.local/share/godot/SMCE
- Run SMCE and click on the top left bar and then choose the modified world


## Android Studio
- In Android studio’s welcome screen, press “open” and then choose SmartCarApp from group-17 folder found at `group-17/SmartCarApp`
- Build the project by clicking on the green hammer icon or by pressing `CTRL+F9`.
- Click on Tools > Device Manager. Click on “Create device” then on “New Hardware Profile” set the screen size to 6,53 inch and the resolution to 1080 x 2340 and ram to 1536 mb. Press “finish”
- Run the app with the created device

## Mosquitto
- Open a command prompt in the mosquitto directory
- Start the MQTT broker locally by using the command `mosquitto -v`
 
