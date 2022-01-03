<p align="center">
  <!--img width="300" src="https://github.com/dmtzs/SmartTerrariumR/blob/master/WikiAssets/GDLogo.png" alt="GDCode-logo"-->
  <h1 align="center" style="margin: 0 auto 0 auto;">Instructivo</h1>
  <h5 align="center" style="margin: 0 auto 0 auto;">Smart terrarium versión en español</h5>
</p>

# Instrucciones sobre como usar la aplicación
La aplicación está desarrollada de tal manera que cada vez que se inicia la raspberry en la cual se corre la aplicación por lo que verás la siguiente imagen de carga en lo que se inicia de manera correcta la aplicación:

<p align= "center">
   <img width= "200" src= "https://github.com/dmtzs/SmartTerrariumR/blob/master/WikiAssets/loading.png">
</p>

Si se nota que se tarda demasiado en iniciar hay algún problema e intente reiniciando si no contacte a gd-code@outlook.com.
<br>
De lo contrario no habrá problema y se podrá iniciar la aplicación mostrando la siguiente imagen de bienvenida a la que para quitarla solo se debe presionar el botón de cargar:

<p align= "center">
   <img width= "600" src= "https://github.com/dmtzs/SmartTerrariumR/blob/master/WikiAssets/welcome.png">
</p>

## Descripciones de pantallas
Lo primero que nos saldrá después de la pantalla de bienvenida nos saldrá el siguiente panel en el que se muestra información de nuestro terrario.

### Modo automático
El panel debajo es el panel del modo automático que se pone por default en el cual solo veremos temperaturas y porcentaje de humedad junto con un botón indicando el estado de los focos si están encendidos o no en el cual el botón grande rojo es que están apagados y si se pone en verde es de encendido y el botón de una luna y un sol tiene que ver con si es de día o de noche y dependiendo de eso es el foco que se encenderá.
<br>
De igual manera si la temperatura baja de cierto rango se encienden los focos, validando si debe ser el de día o el de noche.
<br>
En cuanto a la humedad si baja de cierto porcentaje se activará la bomba de agua para humedecer más el terrario verficando si ya se subió le porcentaje al establecido por usted mismo.

<p align= "center">
   <img width= "600" src= "https://github.com/dmtzs/SmartTerrariumR/blob/master/WikiAssets/monitor.png">
</p>

### Modo manual
Descripción de modo manual aquí.

### Barra de navegación
Si notamos en las imágenes anteriores podemos observar que en la esquina superior izquierda hay un botón con la leyenda de "Menú" si presionamos ese botón se abrirá la barra de navegación para navegar entre pantallas de la aplicación en la que se muestran las siguientes opciones:
* Monitoreó de terrario: Paneles de monitoreo acorde a si el modo manual o automático esté activado.
* Configuración: Configuración de rangos de temperatura y humedad para el modo automático de la aplicación.
* Modo de operación: Alternar entre activación de modo automático y modo manual.
* Manual de usuario: Panel en el que se muestra un código QR para dirigir al presente manual de usuario.
* Contacto: Panel en el que se muestra información para poder contactarnos en caso de problemas, mejoras o modificaciones.
* Botón de reinicio: Si falla la aplicación o notas un detalle esta es una buena opción para inicializar de nuevo todo y ver si se corrige el error.

Finalmente debajo una imagen de cómo se ve esta barra de navegación:

<p align= "center">
   <img width= "200" src= "https://github.com/dmtzs/SmartTerrariumR/blob/master/WikiAssets/navbar.png">
</p>

### Panel de configuración
En este panel podremos configurar los rangos de las temperaturas y la humedad.
<br>
* Temperatura reserva de agua: Claramente para poder rociar de agua el terrario y rellenar el mismo bebedero se necesita una reserva de agua la cual se mantiene caliente con una resistencia que calienta el agua, esa temperatura sirve para mantener esa agua a la temperatura cálida deseada
* Temperatura terrario: En este caso es es la temperatura que en caso de que el sensor la detecte a ese nivel se activan los focos térmicos para poder subir la temperatura.
* Humedad de terrario: Para esto es en caso de que el porcentaje de la humedad llegue a esa porcentaje definido en este campo se activa la bomba de agua para humedecer el terrario y aumentar el porcentaje de humedad del mismo.

De igual manera se puede notar que salen unos números de fondo en los campos y significa los rangos configurados por default en la aplicación lo cual solo al dar clic se pueden cambiar ya que al dar clic sobre el campo saldrá un teclado virtual para ingresar números.

<p align= "center">
   <img width= "600" src= "https://github.com/dmtzs/SmartTerrariumR/blob/master/WikiAssets/config.png">
</p>