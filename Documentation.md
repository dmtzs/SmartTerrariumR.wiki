# Considerations
* The app only runs in Windows and Linux operative systems, apple operative systems are intentionally not supported!.
* The app works in 64 bits operative systems, in this case the app is been builded to run in a reaspberry pi 4B+ with a capability to have an 64 bits ARM operative systems.
* The app has not been tested in previous raspberry board of 32 bits.
* For the requirements we install pipreqs, so then we execute the next command in order to create our requirements txt files:
```
pipreqs path/to/code
```

# Installation
## InstalacionBase script
This script will configure our project after being cloned from the github repository in order to protect more our code of the part of the server.
<br>
There are 3 options that we can execute in this script and please execcute first the one which is of help in order to show more information about the other options.
* ``python3 InstalacionBase.py --help``
* ``python3 InstalacionBase.py --install``
* ``python3 InstalacionBase.py --exes``

## Manual commands
If you want to put in production by hand please follow the nex instructions.
<br>
* Run the next command in windows:
```
pyinstaller --noconfirm --onefile --windowed --icon "./resources/Imgs/serverIco.ico" --add-data "./resources/Flask/app;app/" --add-data "./resources/Flask/TerrariumLib;TerrariumLib/" "./resources/Flask/main.py"
```
* Or run the next command in linux:
```
pyinstaller --noconfirm --onefile --windowed --icon "./resources/Imgs/serverIco.xbm" --add-data "./resources/Flask/app:app/" --add-data "./resources/Flask/TerrariumLib:TerrariumLib/" "./resources/Flask/main.py"
```

# This wiki is still on development and more information will be added.