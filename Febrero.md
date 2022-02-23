# Semana 1

Durante esta semana he instalado y probado el nuevo sistema operativo Raspberry OS de 64-bits que salió el 25 de enero de 2022. He elegido este sistema operativo ya que su rendimiento, como se esperaba, era superior al sistema de 32-bit. https://www.phoronix.com/scan.php?page=article&item=raspberrypi-32bit-64bit&num=2

Para instalar este sistema operativo he tenido que descargar la aplicación de Raspberry Imager en mi ordenador, instalarlo en la tarjeta micro SD y ponerlo en la Raspberry. Posteriormente tenía que instalar tensorflow, pero en este sistema operativo no es tan fácil como en otros, después de investigar durante horas encontré la solución aqui: https://tf.kmtea.eu/ .También instalé opencv y todas sus dependencias.

Después de instalar todo era hora de probar si la cámara funciona bien, instalé la librería de picamera pero en este sistema operativo no funciona aún, ya que da un error de libmmal.so, por lo tanto para leer de la cámara tuve utilizar la función de OpenCV. 

# Semana 2

