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

## Preparar rasp para el arduino
- [Permisos puerto serial](https://askubuntu.com/questions/58119/changing-permissions-on-serial-port)
- De igual forma se podría usar un script para automatizar estos pasos necesarios de manera obligatoria
- Comando: sudo usermod -a -G dialout $USER
- Para checar proceso de python: ps aux | grep python3
- Para la pantalla táctil aunque en este caso es porque es la pantalla que se compró, puede que esto cambie:
```
git clone https://github.com/goodtft/LCD-show.git
```

```
chmod -R 755 LCD-show
```

```
sudo ./LCD7B-show
```

Para evitar que se apague la pantalla en raspberry pi os dar clic [aquí](https://espaciotecnologico.co/deshabilitar-apagado-automatico-pantalla-raspberry/)

## Control de versiones
Algo común es realizar el manejo de versiones mediante 3 números: X.Y.Z y cada uno indica una cosa diferente:

- El primero (X) se le conoce como versión mayor y nos indica la versión principal del software. Ejemplo: 1.0.0, 3.0.0
- El segundo (Y) se le conoce como versión menor y nos indica nuevas funcionalidades. Ejemplo: 1.2.0, 3.3.0
- El tercero (Z) se le conoce como revisión y nos indica que se hizo una revisión del código por algun fallo. Ejemplo: 1.2.2, 3.3.4

¿cómo sabemos cuando cambiarlos y cuál cambiar?

- Versión mayor o X, cuando agreguemos nuevas funcionalidades importantes, puede ser como un nuevo modulo o característica clave para la funcionalidad.
- Versión menor o Y, cuando hacemos correcciones menores, cuando arreglamos un error y se agregan funcionalidades que no son cruciales para el proyecto.
- Revisión o Z, cada vez que entregamos el proyecto.

## Scripts extras
### Variables de entorno
- Para obtener variable de entorno desde node [clic aquí](https://qastack.mx/programming/4870328/read-environment-variables-in-node-js)
- Para cambiar variable de entorno pasar lo escrito antes en el programa de extras aquí
- Instalar archivo deb desde línea de comandos posicionarse en la ruta:
```bash
sudo dpkg -i NombreDelArchivodeb
```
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

Se debe crear un archivo bash para colocar ese archivo en apps de inicio y a través de el se pueda iniciar la aplicación.
El archivo bash debe contener lo siguiente:
```bash
#!/bin/bash
cd ~/rutaAbsolutaParaLaApp/SmartTerrariumR
exec ./SmartTerra.AppImage
```
A su vez desde terminal se debe guardar en la siguiente ruta para agregar el archivo bash como app de inicio:
```
/home/actualUsuario/.config/autostart/startTerra.sh.desktop
```

y el contenido del archivo desktop debe ser:
```desktop
[Desktop Entry]
Type=Application
Exec=/home/diego/Documents/SmartTerrariumR/startTerra.sh
Hidden=false
NoDisplay=false
X-GNOME-Autostart-enabled=true
Name[es]=Smart Terrarium
Name=Smart Terrarium
Comment[es]=Inits the application of the smart terrarium
Comment=Inits the application of the smart terrarium
X-GNOME-Autostart-Delay= 3
```
### Configurar vscode en caso de no detectar bibliotecas creadas por uno mismo
Hay veces que pasa esto y para solucionarlo se debe crear una carpeta llamada ``.vscode`` y dentro crear el archivo ``settings.json`` el cual debe de tener el siguiente contenido:
```json
{
    "python.analysis.extraPaths": [
        "./sources"
    ],
    "git.ignoreLimitWarning": true
}
```
Para configurar que se inicie desde el inicio la app en modo dev se debe crear el archivo ``displayDev.desktop`` en la ruta especificada debajo, si no se puede con el comando solo agregar sudo al inicio del mismo:
```
nano /etc/xdg/autostart/displayDev.desktop
```

## Script de bash para instalar todas las dependencias de bash que necesito en el SO de Ubuntu nada más:
```bash
#!/bin/bash

# Install Python dependencies
echo "Installing Python dependencies..."
pip3 install -r requirements.txt
if [ $? -eq 0 ]; then
    echo "Python dependencies installed successfully."
else
    echo "Failed to install Python dependencies."
fi

# Install curl
echo "Installing curl..."
sudo apt install curl
if [ $? -eq 0 ]; then
    echo "curl installed successfully."
else
    echo "Failed to install curl."
fi

# Install Node.js
echo "Installing Node.js..."
curl -sL https://deb.nodesource.com/setup_14.x | sudo bash -
cat /etc/apt/sources.list.d/nodesource.list
sudo apt update
sudo apt install -y nodejs
if [ $? -eq 0 ]; then
    echo "Node.js installed successfully."
else
    echo "Failed to install Node.js."
fi

# Install npm packages
echo "Installing npm packages..."
npm install wait-port --save-prod
npm install electron electron-builder --save-dev
if [ $? -eq 0 ]; then
    echo "npm packages installed successfully."
else
    echo "Failed to install npm packages."
fi

echo "All commands have been executed."
```

No hay que olvidar el comando a ejecutar para el archivo bash darle permisos de ejecución que sería el siguiente comando:
```
chmod +x nombre_de_archivo.sh
```
## Clonar repo usando https
```
git clone https://github.com/gd-code-md/SmartTerrariumR.git
```

## Para compilar el programa en C `configureProject.c` se debe ejecutar el siguiente comando (La aprte final de .out tal vez no sea necesario):
```
gcc -o configureProject.out configureProject.c -lcurl -lminizip
```