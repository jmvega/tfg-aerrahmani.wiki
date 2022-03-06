Durante esta semana he comprobado que la única manera para poder utilizar la cámara en Raspberry OS 64-bit es con la librería de opencv.

Lo primero que observé al utilizar esta librería era que al visualizar la cámara se veía de color rosa y a muy pocos cuadros por segundo (unos 5fps).

Para arreglar esto tuve que bajar la resolución a 640x480 y además utilizar threads para subir el rendimiento.