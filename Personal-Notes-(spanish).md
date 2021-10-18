 # Notas para la aplicación

## Cosas electron
- Generar ejecutable para proteger el código, checar si se puede hacer via comandos y ver si es más fácil distribuir el ejecutable o primero el código y sobre la rasp ejecutar los comandos de creación del ejecutable y después borrar el repositorio correspondiente.

- Para ejecutar un exe desde electron clic [aquí](https://es.stackoverflow.com/questions/296961/c%C3%B3mo-ejecuto-un-archivo-ejecutable-desde-javascript-o-nodejs)
<br><br>
Crea paquete json para modificarlo posteriormente aunque es para crear proyecto de nodejs

```
npm init
```

Para instalar electron
```
npm install electron --save-dev
```

Para ejecutar el electron-builder primero se debe de instalar la misma biblioteca
``` npm install electron-builder --save-dev ```
y para crear el ejecutable de electron es el siguiente
``` npm run dist ```

### En linux
Instalar node
```
sudo apt install nodejs
```
Instalar npm
```
sudo apt install npm
```

"start": "electron index.js" -> en linux, archivo: package.json
//"start": "electron ." -> en windows, archivo: package.json

Si en linux se tiene problemas para ejecutar lo de flask:
[Ejecutar correctamente flask](https://medium.com/@sanzidkawsar/the-python-flask-problem-oserror-errno-98-address-already-in-use-flask-49daaccaef4f)

Para personalizar la barra de menú del electron en caso de que se quiera:
```javascript
const template= [
    {
        label: "Reiniciar",
        submenu: [
            {
                label: "reiniciar sistema",
                accelerator: "Alt+F4",
                click(){
                    exec('taskkill /IM "python.exe" /F');
                    //exec('pkill -xf "python3 ./Flask/main.py"');
                    //exec('reboot');
                    //Queda pendiente función para validar sistema operativo, si es mac no se ejecuta la app si no ejecutar el kill correspondiente.
                    app.quit();
                }
            }
        ]
    }
];
```

Para builder de electron [clic aquí](https://www.electron.build/configuration/configuration)

## Archivo json -> appData
- Continuar creando el archivo json en donde se tomará alguna de las configuraciones de la app como los rangos de las temperaturas, humedad, etc
- Continuar agregando mas cosas que nos interesen que se quede en ese archivo como configuración de la app
- Los rangos de humedad y temperaturas es para que el usuario defina que si baja de esos rangos se active lo que debe activarse
- El estado de los focos es para que el usuario indique qué foco es el que se debe de encender en caso la temperatura del terrario baje del rango que el usuario desea
- Los nombres de usuario es para mostrarle algunas cosas de la app con su nombre para ese sentimiento de pertenencia
- Lo que está antes de la configuración es para mostrar un poco de info general de la app.
- Lo de modo app es para que se inicie en modo automático de manera predeterminada

## Preparar rasp para el arduino
- [Permisos puerto serial](https://askubuntu.com/questions/58119/changing-permissions-on-serial-port)
- De igual forma se podría usar un script para automatizar estos pasos necesarios de manera obligatoria
- Comando: sudo usermod -a -G dialout $USER
- [Teclado matricial físico](https://descubrearduino.com/conectar-teclado-a-raspberry-pi/)
- [Teclado html](https://www.youtube.com/watch?v=uGohVJhgSN8&t=594s)
- [Teclado jquery](https://www.jose-aguilar.com/blog/teclado-virtual-con-jquery/)
- Para checar proceso de python: ps -ef | grep python3
- Para la pantalla táctil: sudo ./LCD7B-show

## Control de versiones
Algo común es realizar el manejo de versiones mediante 3 números: X.Y.Z y cada uno indica una cosa diferente:

- El primero (X) se le conoce como versión mayor y nos indica la versión principal del software. Ejemplo: 1.0.0, 3.0.0
- El segundo (Y) se le conoce como versión menor y nos indica nuevas funcionalidades. Ejemplo: 1.2.0, 3.3.0
- El tercero (Z) se le conoce como revisión y nos indica que se hizo una revisión del código por algun fallo. Ejemplo: 1.2.2, 3.3.4

¿cómo sabemos cuando cambiarlos y cuál cambiar?

- Versión mayor o X, cuando agreguemos nuevas funcionalidades importantes, puede ser como un nuevo modulo o característica clave para la funcionalidad.
- Versión menor o Y, cuando hacemos correcciones menores, cuando arreglamos un error y se agregan funcionalidades que no son cruciales para el proyecto.
- Revisión o Z, cada vez que entregamos el proyecto.

## Comando comentarios adicionales desde terminal git
- git commit -m "Title" -m "Description .........."

## Para la opción exeFlask del script InstalacionBase
- Hace falta eliminar appData.json dentro de la carpeta resources y tal vez más cosas.
- Borrar carpeta dist vacía después de haber movido el ejecutable de flask.
- Borrar en la altura del archivo InstalacionBase todos los demás archivos que no se utilizarán más.

## Scripts extras
### Variables de entorno
- Para obtener variable de entorno desde node [clic aquí](https://qastack.mx/programming/4870328/read-environment-variables-in-node-js)
- Para cambiar variable de entorno pasar lo escrito antes en el programa de extras aquí
- Instalar archivo deb desde línea de comandos posicionarse en la ruta:
```
sudo dpkg -i NombreDelArchivodeb
```
- El directorio en el que está la aplicación instalada es: /opt/TerrariumApp/terrario-app.
- Para distribuir la aplicación [clic aquí](https://ichi.pro/es/empaquetado-y-distribucion-de-aplicaciones-de-electron-usando-electron-builder-54012524198105)
- Script de python para manejar variables de entorno
```python
import os

#print(os.getenv("SHELL"))
#print(os.getenv("SESSION_MANAGER"))

#Esto en linux no setea realmente la variable de entorno porque se debe de ejecutar el programa para que esto sirva
#os.environ["PRUEBA"]= "/bin/bash"
os.environ.setdefault("PRUEBA", "Nuevo_valor")
print(os.environ["PRUEBA"])

if "PRUEBA" in os.environ:
    print("Existe")
else:
    print("No existe")

print("Borrando variable")
os.environ.pop("PRUEBA")
```
### Para listar los puertos serial que usan actualmente
```python

import serial.tools.list_ports
ports = list(serial.tools.list_ports.comports())
for p in ports:
    print(p)
```
### Para arrancar una aplicación al iniciarse la raspberry
- Para poder ver la manera de hacer esto dar clic [aquí](https://raspberrypi-espana.es/ejecutar-programa-de-inicio/)
- Otra manera aparente de arrancar aplicación desde el inicio de la raspberry clic [aquí](https://programmerclick.com/article/37061651682/)

### Extra resources en package.json con appData incluido
```json
"extraResources": [
      {
        "from": "resources/",
        "to": "./",
        "filter": [
          "appData.json"
        ]
      },
      {
        "from": "dist/",
        "to": "../",
        "filter": [
          "Server"
        ]
      }
    ],
```

### Para identificar plataforma de 64 o 32 bits
- Dar clic [aquí](https://www.iteramos.com/pregunta/78274/como-puedo-detectar-si-python-se-ejecuta-como-una-aplicacion-de-64-bits)
- De igual manera se recomienda usar el clásico ``platform.system()`` para complementar en cuanto al conocer el sistema operativo más la arquitectura como lo indica el punto anterior en el enlace.
- El enlace paraa ver todas las posibles descargas del IDE de arduino dando clic [aquí](https://www.arduino.cc/en/software)

### Forma original de manual.html
```html
{% extends 'layout.html' %}

{% block title %}
	Modo Manual
{% endblock %}

{%block content %}

<div class="container-fluid h-100" id="indexPage">
	<div class="row m-0 justify-content-center align-items-start h-50">
		<div class="bloqueTempHum">{% include 'includes/humTemp.html' %}</div>
	</div>

	<div class="row justify-content-around h-auto DiaNoche">
		{% include 'includes/diaNoche.html' %}
		<div class="col botonesManual">
			<div class="row justify-content-center">
				<button type="button" class="bot-rellenar-bebedero manual-buttons disable_inputs"
					id="rellenar-bebedero">
					Rellenar bebedero
				</button>
			</div>
			<div class="row justify-content-center">
				<button type="button" class="bot-humedecer-terrario manual-buttons disable_inputs" id="humedecer">
					Humedecer
				</button>
			</div>
		</div>
	</div>
</div>
{% endblock %}
```