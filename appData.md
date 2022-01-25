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

## Main fields
* ``autor``:
* ``nombre-app``:
* ``version``:
* ``descripcion-app``:
* ``correo``:
* ``actualizacion``:
* ``fecha-lanzamiento``:
* ``usuario``:
* ``repositorio-info``:
* ``configuracion``:
* ``api-credentials``:
* ``updates``:

### ``usuario`` sub fields

### ``repositorio-info`` sub fields

### ``configuracion`` sub fields

### ``api-credentials`` sub fields

### ``updates`` sub fields