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
