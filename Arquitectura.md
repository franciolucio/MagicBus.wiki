# Detalle del Proyecto

Nuestro proyecto se almacena en un repositorio Github. Este cuenta con un Readme.md y la Wiki, en donde se detalla toda la información relevante de la Aplicación. Este a su vez se encuentra separado en dos carpetas, una con el Backend y otra con el Frontend.
<br>
En el BackEnd vamos a utilizar como lenguaje Java 8 y expondremos servicios REST que nos permitirán interactuar con el modelo del dominio y acceder a la DB. Para la persistencia la tecnología seleccionada fue Spring + Hibernate with XML.
<br>
En el Frontend consumimos los servicios REST y los manipulamos mediante AngularJS.

***

# Diagrama de la arquitectura

Utilizamos el patrón de arquitectura de software MVC (Modelo-Vista-Controlador).

![](https://github.com/franciolucio/MagicBus/blob/master/Docs/MVC.png)

### CLIENTE
1) El Usuario mediante la Vista realiza una solicitud a la Aplicación. 
### CLIENTE -> SERVIDOR
2) El Controlador (Cliente) interactúa con el Modelo (Servidor) mediante una Request-hhtp-put/get.
### SERVIDOR
3) El Modelo interactúa con la Base de Datos, realizando Querys y recibiendo la información solicitada.
### SERVIDOR -> CLIENTE
4) El Modelo (Servidor) le envía la información solicitada al Controlador (Cliente).
### CLIENTE
5) El Controlador procesa la información recibida y se la envía a la Vista.
6) La información solicitada es entregada al Usuario mediante la Vista.

<br>

![](https://github.com/franciolucio/MagicBus/blob/master/Docs/http_Protocol.jpg)