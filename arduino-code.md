<p align="center">
  <img width="300" src="https://github.com/dmtzs/SmartTerrariumR/blob/master/WikiAssets/GDLogo.png" alt="GDCode-logo">
  <h1 align="center" style="margin: 0 auto 0 auto;">Smart terrarium</h1>
  <h5 align="center" style="margin: 0 auto 0 auto;">Documentation Arduino</h5>
</p>

# General description
In this part we are going to describe each of the methods that are in each file which titles are the ones below.
This code of the arduino is for manipulate all other components to make smart the terrarium like the humidity system and the refill of the drinker and also for get the actual parameters of humidity, temperature in the environment and of the reserve of the water.

# Funciones.cpp
This file contain all the functions used on the project.
Below we are going to start the description of the methods that appears in this file:
## setupProyecto
## sensorSumergible
## floatingSensor
## TempHum
## inicio
## eventoSerial
## sendSerialRasp
## chooseAction
## rellenarBebederoManual
## focosEncendidosManual
## humedecerTerrarioManual
## humedecerTerrarioAuto
## reserveWaterAuto
## focosEncendidosAuto
## rellenarBebederoAuto

# Extern.h
This file is only for set an extern variable that works as a global one
# Funciones.h
In this file are declared the prototype functions for been used in another part of the program. Something similar like extern functions.

# Global.h
This file is for set the global variables used in the program, is only for the funciones.cpp file because its imported there but the difference between the ``extern.h`` and this file is that the extern can be used in whatever part of the program without importing it and the global should be imported.

# RaspSerial.ino
Here is the core of the program.
This file is in charge of send the instructions and call all the functions that are in the ``funciones.cpp`` file in order to make the program work like should work.

Here we have 3 main functions that will be described below:
* ``setup``:
* ``loop``: 
* ``serialEvent``: 