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



