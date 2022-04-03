# Semana 1 

Después de lo que hice la semana pasada, era hora de comprobarlo en la raspberry, no pude conseguir que funcionase ya que obtengo errores de dependencias con el tensorflow. Tensorflow tiene problemas de dependencias con la librería object_detection, por lo que tuve que convertir mi modelo de tensorflow que utilicé en mi cpu a tensorflow lite, obteniendo un rendimiento de aproximadamente 2 fps en la raspberry y de 5 fps en la cpu de mi ordenador.

# Semana 3 y 4

Después de tener muchos problemas con la instalación de la librería de object_detector con tensorflow en la raspberry he decidido crear todos los modelos en mi ordenador y convertirlos a tensorflow lite y de esta manera utilizar estos modelos creados en la raspberry. Para poder crear estos modelos hay que instalar: tflite-model-maker y pycocotools.

Lo primero que hice fue elegir una arquitectura de modelo de detección de objetos (EfficientDet-Lite[0-4]). Las diferencias entre estas arquitecturas son la latencia y la precisión de cada una de ellas.

![](https://github.com/jmvega/tfg-aerrahmani/blob/main/images/arquitecturas.png)

Ahora toca elegir una de estas arquitecturas probando cual es la más adecuada para este caso:

ARQ0:

![](https://github.com/jmvega/tfg-aerrahmani/blob/main/images/eff0.png)

ARQ1:

![](https://github.com/jmvega/tfg-aerrahmani/blob/main/images/eff1.png)

ARQ2:

![](https://github.com/jmvega/tfg-aerrahmani/blob/main/images/eff2.png)

Observando los resultados que he obtenido he visto que las arquitecturas 1 y 2 dan una latencia mayor que la arquitectura 0, también tienen una precisión ligeramente mayor, pero para la raspberry se prefiere tener una mejor latencia que una mejor precisión, por lo tanto he elegido la arquitectura EfficientDet-Lite0.

También se puede hacer una cuantización del modelo, esto se utiliza para optimizar el modelo y reducir el tamaño y la latencia de este.

![](https://github.com/jmvega/tfg-aerrahmani/blob/main/images/esquemalite.jpg)

![](https://github.com/jmvega/tfg-aerrahmani/blob/main/images/esquemalite2.png)


Durante estas semanas también he creado dataset para detección de mascarillas:

![](https://github.com/jmvega/tfg-aerrahmani/blob/main/images/mascarillapuesta.png)

![](https://github.com/jmvega/tfg-aerrahmani/blob/main/images/mascarillabajada.png)

Podemos observar que incluso con las mascarilla mal puesta la detecta como si no la llevase.





