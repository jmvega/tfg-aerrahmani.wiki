Durante este mes he añadido una nueva funcionalidad: Un servidor con doble factor de autenticación para poder acceder a la imagen que se obtiene en la raspberry, de este modo podemos observar las detecciones fuera de la raspberry.

Para esto he utilizado Flask, un framework minimalista escrito en Python que permite crear aplicaciones web rápidamente.

De momento he creado una aplicación para poder utilizar Flask en localhost, más adelante implementaré que se pueda acceder a la aplicación a través de internet (de manera segura).

# Implementación 2FA

![](https://github.com/jmvega/tfg-aerrahmani/blob/main/ServerFlask/images/2fa.png)

Lo primero que he hecho ha sido almacenar en un archivo el usuario que tiene permiso para poder acceder a la aplicación de la siguiente manera: 
1) Login
2) Contraseña del ususario (hash)
3) Correo electrónico del usuario

La contraseña no la he almacenado en claro, he hecho una hash de 256 bit, prácticamente imposible de romper con ordenadores actuales, ya que las posibles combinaciones son 1,1x10⁷⁷.

Para iniciar sesión, el servidor comprobará en el archivo login.txt si el usuario existe, posteriormente enviará un correo a la dirección enlazada al usuario. 

- ¿Cómo funciona 2FA?
 1) El usuario inicia sesión en la aplicación
 2) El servidor comprueba que existe usuario y envía al correo una código de un solo uso
 3) El usuario introduce el código correspondiente

![](https://github.com/jmvega/tfg-aerrahmani/blob/main/ServerFlask/images/login.png)

Esta imagen corresponde con la primera pantalla del login, en el que el único usuario permitido debe iniciar sesión.

![](https://github.com/jmvega/tfg-aerrahmani/blob/main/ServerFlask/images/auth.png)

Esta segunda pantalla aparecerá cuando el usuario inicie sesión de manera satisfactoria, en la que se envía un secreto al correo del usuario, posteriormente este debe copiar el código y pegarlo en la aplicación de Google Authenticator y seleccionar el código con tiempo, en el que pasado un tiempo el código dejará de tener validez y se tendrá que pedir otro secreto, cuando se obtiene el código temporal se deberá introducir en esta la pantalla de la imagen superior.

![](https://github.com/jmvega/tfg-aerrahmani/blob/main/ServerFlask/images/1.png)

Cuando el usuario se haya autenticado podrá observar la siguiente pantalla en el que aparecerá el vídeo con las detecciones en tiempo real

![](https://github.com/jmvega/tfg-aerrahmani/blob/main/ServerFlask/images/2.png)
![](https://github.com/jmvega/tfg-aerrahmani/blob/main/ServerFlask/images/3.png)
![](https://github.com/jmvega/tfg-aerrahmani/blob/main/ServerFlask/images/4.png)

En estas imágenes podemos observar como funciona la detección con distintos ángulos.
Se puede observar que cuando la persona está de frente tiene un 90% o más de fiabilidad, mientras que de perfil tiene un 70%, esto se debe a que las imágenes con las que he entrenado el detector son en su mayoría caras de frente.

Para la próxima semana debo cambiar la manera en la que se envían los correos ya que gmail dejará de funcionar para estos casos, y hacer que el servidor funcione con una IP fija.