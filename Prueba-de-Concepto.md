# Descripción

La prueba de concepto consiste en crear clientes mediante el ingreso web (sin login), esto debe cargar la base de datos y permitir visualizar los clientes en un mapa (API google maps).

***
# Arquitectura

![](https://github.com/franciolucio/MagicBus/blob/master/Docs/MVC.png)

1) El Usuario carga la Vista para ver las ubicaciones de los clientes en un mapa de Google. 
2) El Controlador interactúa con el Modelo mediante una Request-http-get pidiéndole los clientes registrados.
3) El Modelo interactúa con la Base de Datos realizando una Query y recibiendo todos los clientes que fueron cargados en la base previamente.
4) El Modelo le envía un json con la información de todos los clientes al Controller.
5) El Controller procesa la información recibida, interactúa con la API de Google Maps, genera el mapa con las ubicaciones de los clientes y le envía la información a la vista.
6) Mediante la Vista se le muestra al usuario un mapa con las imágenes de todos los clientes ubicados en sus correspondientes domicilios con el detalle de los mismos a la derecha del mapa.

***
# Caso de Uso

+ COMO USUARIO ADMINISTRADOR QUIERO PODER VER LA UBICACIÓN EN UN MAPA DE LAS CASAS DE LOS PASAJEROS
<br>
Al ingresar se visualizara un listado de usuarios denostando nombre, apellido y dirección; junto con un mapa con los markers en las ubicaciones correspondientes a las direcciones de los usuarios.

***
# Diagrama de la Prueba de Concepto

<IMG SRC="https://github.com/franciolucio/MagicBus/blob/master/Docs/DiagramaPruebaDeConcepto.png">

***
# Vista

![](https://github.com/franciolucio/MagicBus/blob/master/Docs/Prueba%20de%20Concepto.png)