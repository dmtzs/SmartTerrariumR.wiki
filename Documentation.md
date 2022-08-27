<p align="center">
  <!--<img width="300" src="https://github.com/dmtzs/SmartTerrariumR/blob/master/WikiAssets/GDLogo.png" alt="GDCode-logo">-->
  <h1 align="center" style="margin: 0 auto 0 auto;">Smart terrarium</h1>
  <h5 align="center" style="margin: 0 auto 0 auto;">Documentation_v1.0.0</h5>
</p>

# Considerations
* The app only runs in Windows and Linux operative systems, apple operative systems are intentionally not supported!.
* The app works in 64 bits operative systems, in this case the app is been builded to run in a reaspberry pi 4B+ with a capability to have an 64 bits ARM operative systems.
* The app has not been tested in previous raspberry board of 32 bits.
* For the requirements we install pipreqs, so then we execute the next command in order to create our requirements txt files:
```
pipreqs path/to/code
```

# Set application to production (Linux only)
## InstalacionBase script
This script will configure our project after being cloned from the github repository in order to protect more our code of the part of the server.
<br>
There are 3 options that we can execute in this script and please execcute first the one which is of help in order to show more information about the other options.
```
python3 InstalacionBase.py --help
```

```
python3 InstalacionBase.py --install
```

```
python3 InstalacionBase.py --exes
```

## Manual commands
If you want to put in production by hand please follow the nex instructions.
<br>
Run the next command:
```
pyinstaller --noconfirm --onefile --windowed --icon "./resources/Imgs/serverIco.xbm" --add-data "./resources/Flask/app:app/" --add-data "./resources/Flask/TerrariumLib:TerrariumLib/" "./resources/Flask/main.py"
```
Now you need to create a sh script that will have the name of ``startTerra.sh`` and should contain the next code:
```bash
#!/bin/bash

cd ~/Documents/SmartTerrariumR
exec ./SmartTerra.AppImage
```
Also dont forget to add execution permissions to the ``startTerra.sh`` file with the next command:
```
chmod +x startTerra.sh
```
Another option for executing only with the user is:
```
chmod 744 startTerra.sh
```

After the previous step this another file should be created in order to start the ``startTerra.sh`` file and should have the name of ``startTerra.sh.desktop`` and should contain:
```desktop
[Desktop Entry]
Type=Application
Exec=/home/yourUser/Documents/SmartTerrariumR/startTerra.sh
Hidden=false
NoDisplay=false
X-GNOME-Autostart-enabled=true
Name[es]=Smart Terrarium
Name=Smart Terrarium
Comment[es]=Inits the application of the smart terrarium
Comment=Inits the application of the smart terrarium
```
And the previous file exposed should be created in the next path and of not exists that folders should be created:
```
/home/yourUser/.config/autostart
```
In the previous command exposed the folders that should be created if dont exists are:
* .config
* autostart

## Release storage
For this specific case we are using box cloud for store all this necessary releases for update the assets used in this project.
Click [here]() to go to the part in which this is stored. Of course, you should enter your credentials before.

# This wiki is still on development and more information will be added.