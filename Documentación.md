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
C# para el juego junto con PUNv2 (Photon es un frame de desarrollo de juegos multijugador en tiempo real que es rápido, ágil y flexible. Consta de un servidor y múltiples SDK de cliente para las principales plataformas.).
La conexión inicial de los clientes va a un servidor Photon, que proporciona la lista de regiones disponibles.
Cada región está completamente separada de las demás y consta de un servidor maestro (para emparejar) y servidores de juegos (salas de alojamiento). Aqui muestro un diagrama de la manera de conexion de PUN:

![image](https://imgur.com/rHP3ZXO.png)

Y la manera de conectarse los clientes entre si:
![image](https://imgur.com/W6U5idx.png)

JavaScript para la API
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


