# Documentación JLM AMS2
## Motivació
Manca de tutoriales de juegos online de poker. Conocimiento de normas y reglamento.

## Descripció del projecte
Aplicación desarrollada con C# para jugar al póker online en Unity.

## Diagrama de desplegament
La aplicacion constara de una pantalla para hacer el login la cual se conectara a una API WEB que tendra acceso a la DBMongo Atlas y permitira logearse y modificar la cantidad de fichas del player.
Despues de logearse saltara la pantalla del lobby la cual nos dara acceso a empezar partidas multijugador.
permaneceremos en el lobby hasta que se conecten los suficientes usuarios para poder empezar una mano.
Al tener todos los players necesarios entraremos en la mesa del numero de players correspondiente, se jugara la partida y Al finalizar las fichas de los jugadores se actualizaran dependiendo si han ganado fichas o perdido.
Una vez terminada la partida se volvera a el lobby

![image](https://i.imgur.com/4LAryGt.png)

## Specs no funcionals (entre d'altres: llenguatges utilitzats, frameworks, serveis de producció, etc.)
* Unity es el motor de videojuegos para el que se realizará el complemento. Este motor permite crear videojuegos y aplicaciones interactivas para múltiples plataformas (Windows, Mac, Linux, 
Android, iOS, Windows Phone, Web, PlayStation 4, Xbox one, PlayStation Vita, Nintendo Wii U y Nintendo Switch entre otras). Es posible crear tanto aplicaciones con gráficos en dos dimensiones como en tres, reproducir sonido, usar distintos periféricos de entrada como mandos y más. El motor cuenta con una gran comunidad de usuarios activos que aportan valor al motor, la mayoría de la cual se puede encontrar en el foro oficial, además de una tienda virtual en la que se vende contenido variado realizado por los propios usuarios. La aplicación es de pago bajo una suscripción mensual, pero se puede usar de forma gratuita siempre que los beneficios obtenidos con su uso no superen los 100.000 € anuales.
El motor permite ser extendido para añadir funcionalidad tanto al juego como a la interfaz del editor (la ventana con la que se interactúa cuando se usa Unity) mediante el uso del lenguaje de programación C#, creando scripts. Gracias a esto no sólo es posible alterar la lógica del videojuego sino también extender la interfaz sin límites, permitiendo adaptar el motor a cualquier necesidad y extenderlo hasta convertirlo incluso en un programa distinto.
La elección del motor se debe a la grata experiencia previa con el mismo.

* Visual Studio es un IDE (entorno de desarrollo integrado) que permite editar código C#, siendo el editor más conocido y usado para este lenguaje de programación. Tiene gran cantidad de herramientas que ayudan en la edición del código como autocompletar, formato automático del código, seguimiento de referencias, detección de diversos errores en el código antes de compilar, recomendaciones para arreglar problemas comunes y más. Cuenta con tres herramientas que han ayudado notablemente al desarrollo del videojuego: depurador, ventana inmediata, perfilador y explorador de pruebas unitarias.
* C# es un lenguaje de programación orientado a objetos mediante el uso de clases, fuertemente tipado, imperativo, declarativo, funcional y genérico. 
Programas escritos en C# se compilan al lenguaje intermedio CIL 1 que es después ejecutado por una máquina virtual CLR (Entorno en tiempo de ejecución de lenguaje común) que se encuentra dentro del paquete de software .Net Framework. 
El lenguaje fue desarrollado por Microsoft y cuenta con una estandarización ECMA e ISO (aunque las versiones más recientes del lenguaje no están estandarizadas de este modo). Microsoft únicamente desarrolló la máquina virtual que ejecuta el código CIL para el sistema operativo Windows por lo que, con el objetivo de implementar la máquina virtual y el compilador de C# en otros sistemas operativos, nació el proyecto de código abierto Mono. . Debido a que únicamente Mono permite ejecutar C# sin usar Windows, Unity lo usa en lugar de .Net Framework. A partir del año 2014 Microsoft publicó la plataforma llamada .NET Core como un proyecto de código abierto, cubriendo parte del espacio que Mono cubría hasta entonces al ofrecer soporte para sistemas operativos distintos a Windows, además de que el proyecto está publicado bajo la permisiva licencia MIT. En la actualidad el lenguaje se encuentra en la versión 8.0
C# es el único lenguaje de programación soportado por Unity que, al estar implementado usando una versión antigua y alterada de Mono, sólo soporta la versión 3.5 del lenguaje. 

* Photon PUN es una solución networking estable que usa UDP y TCP, programada en C#. Implementa el soporte para establecer conexiones, un protocolo de comunicación con distintos tipos de calidad de servicio, servidor maestro y de matchmaking, RPC, componentes para facilitar la serialización de objetos en Unity y dispone de una cantidad extensa de documentación de la API, tutoriales y ejemplos.
Usa ENet como protocolo base. La empresa creadora de Photon actúa como servidor, por lo que la versión gratuita cuenta con límite de CCU. Es de pago y se requiere de un pago recurrente a lo largo del tiempo para aumentar los límites de la versión gratuita. Photon ofrece un servicio de pago para alojar servidores maestros y de matchmakingy servidores relayen servidores propios.
Aqui muestro un diagrama de la manera de conexion de PUN:

![image](https://imgur.com/rHP3ZXO.png)

Y la manera de conectarse los clientes entre si:

![image](https://imgur.com/W6U5idx.png)

* JavaScript es un lenguaje de programación ligero e interpretado, orientado a objetos con funciones de primera clase. Aunque es más conocido como el lenguaje de scripting para páginas web, muchos entornos no relacionados con el navegador también lo usan, tales como node.js, Apache CouchDB y Adobe Acrobat. Es un lenguaje script multiparadigma, basado en prototipos, dinámico, soporta estilos estilos orientados a objetos, imperativos y declarativos.

## Wireframes (vistes)
### Login
![image](https://imgur.com/TVCJKgv.png)
![image](https://imgur.com/qmtgRRK.png)

### Lobby
![image](https://imgur.com/3OYD9CN.png)
![image](https://imgur.com/EREmc8e.png)
### Table
![image](https://imgur.com/3efphV1.png)
![image](https://imgur.com/Bs8Uw5P.png)

[Video](https://youtu.be/1jEVCe8Ik40)
