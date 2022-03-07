# Semana 1

Durante esta semana he instalado y probado el nuevo sistema operativo Raspberry OS de 64-bits que salió el 25 de enero de 2022. He elegido este sistema operativo ya que su rendimiento, como se esperaba, era superior al sistema de 32-bit. https://www.phoronix.com/scan.php?page=article&item=raspberrypi-32bit-64bit&num=2

Para instalar este sistema operativo he tenido que descargar la aplicación de Raspberry Imager en mi ordenador, instalarlo en la tarjeta micro SD y ponerlo en la Raspberry. Posteriormente tenía que instalar tensorflow, pero en este sistema operativo no es tan fácil como en otros, después de investigar durante horas encontré la solución aqui: https://tf.kmtea.eu/ .También instalé opencv y todas sus dependencias.

Después de instalar todo era hora de probar si la cámara funciona bien, instalé la librería de picamera pero en este sistema operativo no funciona aún, ya que da un error de libmmal.so, por lo tanto para leer de la cámara tuve utilizar la función de OpenCV. 

# Semana 2

Durante esta semana he comprobado que la única manera para poder utilizar la cámara en Raspberry OS 64-bit es con la librería de opencv.

Lo primero que observé al utilizar esta librería era que al visualizar la cámara se veía de color rosa y a muy pocos cuadros por segundo (unos 5fps).

Para arreglar esto tuve que bajar la resolución a 640x480 y además utilizar threads para subir el rendimiento.

Aquí un ejemplo del rendimiento de la cámara sin utilizar threads:

![](https://github.com/jmvega/tfg-aerrahmani/blob/main/camara/rst.png)


Y aquí un ejemplo del rendimiento utilizando threads:

![](https://github.com/jmvega/tfg-aerrahmani/blob/main/camara/rct.png)

Se puede ver que utilizando threads se obtiene una mejora de +10fps.


# Semana 3

Durante esta tercera semana de Febrero he querido implementar la detección de objetos utilizando opencv en la cpu de mi portátil (i7-7700hq). Para esto he utilizado el modelo pre-entrenado MobileNetSSD_deploy.caffemodel, filtrando para que solo se detecten personas y para medir la distancia entre personas he utilizado la librería scipy (solo vale para medir distancias desde un determinado ángulo) utilizando como medida la distancia euclídea.

Video demostración:

![](https://github.com/jmvega/tfg-aerrahmani/blob/main/SD_OpenCV/videos/distancia_video.gif)

En cuanto al rendimiento de este programa en mi cpu:

![](https://github.com/jmvega/tfg-aerrahmani/blob/main/SD_OpenCV/images/orst.png)

![](https://github.com/jmvega/tfg-aerrahmani/blob/main/SD_OpenCV/images/orct.png)

Como podemos observar utilizando threads para leer los frames de la cámara hay una mejora de +15fps

# Semana 4

Para esta última semana de febrero lo que he hecho ha sido hacer lo mismo que la semana pasada solo que utilizando tensorflow para deep learning. Pasos:

* 1. Lo primero que he hecho ha sido crear mi propio dataset, ya que por defecto aparacen 90 tipos de objectos diferentes y solo me interesa la etiqueta persona

* 2. Descargar las imágenes de personas del dataset de coco
* 3. Utilizar la herramienta labelImg para poder seleccionar el bounding box de la persona dentro de la imagen que me he descargado en el paso anterior
* 4. Del paso anterior obtuve ficheros xml que definen el área de la persona dentro de la imagen, junto con las imágenes tendremos que dividir unas cuantas imágenes con sus respectivos ficheros xml para entrenamiento y el resto para tests.

Para esta semana he utilzado el modelo de MobileNetSSD 320x320.

Con esto he conseguido una media de 25 fps (en la cpu de mi portátil), aunque a veces da bajones hasta los 10 fps todo esto con una resolución de 640x480, una mejora de unos 10 fps con respecto a mis pruebas de la semana pasada.






