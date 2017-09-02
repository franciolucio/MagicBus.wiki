# Prueba de Concepto

La prueba de concepto consiste en crear clientes mediante el ingreso web (sin login), esto debe cargar la base de datos y permitir visualizar los clientes en un mapa (API google maps).

***
## Arquitectura

<IMG SRC="https://foundation.djhardwell.com/assets/img/magicbuslogo.png" WIDTH=128 HEIGHT=125>

1) El Usuario mediante la View selecciona el link que le permite ver las ubicaciones de los clientes en un mapa de Google. 
2) El Controlador interactúa con el Modelo mediante una Request-hhtp-get pidiéndole los clientes registrados.
3) El Modelo interactúa con la Base de Datos realizando una Query y recibiendo todos los clientes que fueron cargados en la base previamente.
4) El Modelo le envía un json con la información de todos los clientes al Controller.
5) El Controller procesa la información recibida, interactúa con la API de Google Maps, genera el mapa con las ubicaciones de los clientes y le envía la información a la vista.
6) Mediante la Vista se le muestra al usuario un mapa con las imágenes de todos los clientes ubicados en sus correspondientes domicilios.

### Estado inicial

<IMG SRC="https://foundation.djhardwell.com/assets/img/magicbuslogo.png" WIDTH=128 HEIGHT=125>

### Estado final

<IMG SRC="https://foundation.djhardwell.com/assets/img/magicbuslogo.png" WIDTH=128 HEIGHT=125>