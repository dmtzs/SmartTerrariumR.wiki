<p align="center">
  <img width="300" src="https://github.com/dmtzs/SmartTerrariumR/blob/master/WikiAssets/GDLogo.png" alt="GDCode-logo">
  <h1 align="center" style="margin: 0 auto 0 auto;">Smart terrarium</h1>
  <h5 align="center" style="margin: 0 auto 0 auto;">Documentation appData</h5>
</p>

# Description
This file is for having a control for the configuration of the application so with this if something happens then we are going to be able to keep all the configuration from were was left off.

# Content
We´re going to begin with the json below and we are going to describe more each field in that json file.
Meanwhile below the content of the file ``appData.json``:
```json
{
    "autor": "GDCode labs & studios",
    "nombre-app": "GDCode - Terrarium manager",
    "version": "1.0.0",
    "descripcion-app": "Aplicacion para administrar el terrario de reptiles y mantener su habitat en las condiciones deseadas por el cuidador",
    "correo": "gd-code@outlook.com",
    "actualizacion": "Por definir fecha",
    "fecha-lanzamiento": "Por definir fecha",
    "usuario": {
        "usuario-nl": "Diego Martinez Sanchez",
        "usuario-nc": "Diego"
    },
    "repositorio-info": {
        "repositorio-host": "github",
        "repositorio-herramienta": "git",
        "repositorio-source-https": "https://github.com/dmtzs/SmartTerrariumR.git",
        "repositorio-source-ssh": "git@github.com:dmtzs/SmartTerrariumR.git"
    },
    "configuracion": {
        "modo": 1,
        "dia-noche": 1,
        "modo-dia-noche": 0,
        "temperaturas-rangos": {
            "rangoResAgua": "32",
            "rangoTempDHT": "25.05"
        },
        "humedad-rango": {
            "rangoHumedad": "32.06"
        }
    },
    "api-credentials": {
        "usuario": "ZG10enM=",
        "contrasena": "c25BazNfVGVycmE0TTNsMG4="
    },
    "updates": {
        "assets": {
            "arduino": "RaspSerial.ino.hex",
            "server": "Server",
            "electron": "SmartTerra.AppImage"
        },
        "versions": {
            "arduino": "1.0.0",
            "server": "1.0.0",
            "electron": "1.0.0"
        }
    }
}
```

## Fields
* ``autor``: There is only the author of the application that is us.
* ``nombre-app``: The name of the application.
* ``version``: The actual version of the application.
* ``descripcion-app``: A description about the application.
* ``correo``: The support email to contact us.
* ``actualizacion``: Last update in which this application was updated in production.
* ``fecha-lanzamiento``: The date that was released this application.
* ``usuario``: This contains fields that are going to be used for the owner of this application in produciton.
    * ``usuario-nl``: The long name of the owner.
    * ``usuario-nc``: The short name of the owner.
* ``repositorio-info``: Here we are going to find the information of the repository in which this project is stored, only will appear for the ones with access.
    * ``repositorio-host``: The platform used for store the repository of the project.
    * ``repositorio-herramienta``: The tool used for do all the push, pull request, etc. to the repository.
    * ``repositorio-source-https``: The URL for cloning the repository using https.
    * ``repositorio-source-ssh``: The URL for cloning the repository using ssh.
* ``configuracion``: The configuration used in the application for keep the actual status of the app.
    * ``modo``: The flag that will be used for switch between the automatic and manual mode:
        * ``1``: Automatic mode
        * ``0``: Manual mode
    * ``dia-noche``: This flag is for know which bulb is going to be turned on:
        * ``1``: Day
        * ``0``: Night
    * ``modo-dia-noche``: Still on development
* ``api-credentials``: Credentials for the GDCode API to realize actions for updates.
    * ``usuario``: User for the API to be used for connect us to the API.
    * ``contrasena``: Password for being use into the API for authentication.
* ``updates``: Here is information about some information for updates and versions of the production assets. More about this sub fields will be described after.
    * ``assets``
    * ``versions``