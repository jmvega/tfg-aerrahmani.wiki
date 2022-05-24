# Semana 2 

Esta semana he decidido cambiar la manera en la que se guardan los usuarios que pueden acceder al servidor utilizando sqlite. 

Estos son los campos que hay en la base de datos:
* Email
* Usuario
* Contraseña hasheada

![](https://github.com/jmvega/tfg-aerrahmani/blob/main/images/ejemplobd.png)

He decidido utilizar sqlite en vez de mysql por los siguientes motivos:
* La base de datos se ejecuta en el dispositivo eliminando de esta manera consultas. 
La base de datos y la aplicación se ejecutan a la vez.
* Es mucho mejor para aplicaciones sencillas (como es mi caso), mysql tiene una lista larga de tipos de datos, mientras que sqlite solo acepta Integer, Real, Text y Blob, como solo necesito datos de tipo texto he elegido sqlite
* Útil para sitios con pocos recursos (caso de servidor en la raspberry).
* Útil para servidores con pocos usuarios (como es el caso), sqlite tiene consultas más lentas que mysql pero para este caso no afecta.

También he añadido un nuevo método de envío de email (para verificar al usuario con 2FA), antes utilizaba gmail para poder enviar email pero el 31 de mayo de 2022 gmail dejará de aceptar el servicio de mensajería de terceros, por lo tanto he conseguido el mismo funcionamiento utilizando Outlook.

Esto lo he conseguido utilizando el SMTP (simple mail transfer protocol), he aquí el funcionamiento de este protocolo:
* El servidor del emisor se comunica son un servidor DNS para poder obtener la IP del receptor y este servidor puede brindarle una o más IPs
* El cliente se conecta al servidor SMTP y comunica dirección del remitente, destinatario y el cuerpo del mensaje.
* El SMTP del receptor busca en la DB si existe ese correo y envía el mensaje al correo cliente.
* Por último el receptor recibe el mensaje

Aquí el funcionamiento con un diagrama: 
![](https://github.com/jmvega/tfg-aerrahmani/blob/main/images/smtp.png)

https://www.afternerd.com/blog/smtp/

Para enviar los emails utilizo el puerto 587, ¿por qué?, utilizo el puerto 587 ya que tanto el 587 como el 588 utilizan TLS (seguridad de capa de transporte )lo que hace que el envío de emails sean seguros y se garantice que llegan al usuario

Por último he creado una función de galería dentro del servidor, por lo tanto el usuario puede observar el vídeo de la detección en directo pero también al darle al botón de la galería podrá observar las imágenes de las caras de las personas de aquellas personas que no lleven mascarillas.

Lo primero que se podrá observar al pasar la parte de autenticación será la siguiente pantalla: 

![](https://github.com/jmvega/tfg-aerrahmani/blob/main/images/option.png)

En esta pantalla el usuario deberá elegir entre visualizar la detección en tiempo real o visualizar la galería de imágenes de aquellos que iban sin mascarilla.

Para comprobar esto se puede observar el siguiente vídeo: 
![](https://github.com/jmvega/tfg-aerrahmani/blob/main/images/mask.gif)

Ahora después de la detección podemos observar la galería: 
![](https://github.com/jmvega/tfg-aerrahmani/blob/main/images/galería.png)

Como podemos observar la galería contiene imágenes sin mascarilla, también en la parte superior izquierda hay un botón para poder volver a la parte de visualizar la detección en tiempo real


# Semana 3

En esta semana he hecho los siguientes cambios:
- Añadido tiempos de envío de emails
- Túnel para poder acceder a la app a través de la red

He añadido delay entre los emails que se envían al detectar a una persona (para poder avisar en tiempo real). He creado 3 opciones: cada 30s, cada 1 minuto y cada 2 minutos. No se puede enviar email por cada detección porque outlook detecta que se envían demasiados y bloquea la cuenta. Aquí como se ve la página:


![](https://github.com/jmvega/tfg-aerrahmani/blob/main/images/deteccion1.png)
![](https://github.com/jmvega/tfg-aerrahmani/blob/main/images/detecciones2.png)

También he conseguido que la aplicación sea visible a través de la red. Para esto he utilizado varios servicios de túneles: socketpx,ngrok y localtunnel. Finalmente, después de varias pruebas, me he decantado por localtunnel ya que es más facil de usar y se puede crear un nombre de dominio, además de ser gratuito.

En la siguiente imagen se puede observar como la aplicación está utilizando https(el candado):

![](https://github.com/jmvega/tfg-aerrahmani/blob/main/images/localtunnel1.png)
![](https://github.com/jmvega/tfg-aerrahmani/blob/main/images/localtunnel.png)

He creado un launcher en el que se lanza la aplicación de manera local(127.0.0.1) en el puerto 5000 a la vez que se ejecuta la herramienta de tunneling para poder acceder a la app a través de la red.

