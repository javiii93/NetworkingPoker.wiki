Documentación JLM AMS2
M# otivació
Manca de tutoriales de juegos online de poker. Conocimiento de normas y reglamento.

- descripció del projecte
Aplicación desarrollada con C# para jugar al póker online en Unity.

- diagrama de desplegament
La aplicacion constara de una pantalla para hacer el login la cual se conectara a una API WEB que tendra acceso a la DBMongo Atlas y permitira logearse y modificar la cantidad de fichas del player.
Despues de logearse saltara la pantalla del lobby la cual nos dara acceso a empezar partidas multijugador.
permaneceremos en el lobby hasta que se conecten los suficientes usuarios para poder empezar una mano.
Al tener todos los players necesarios entraremos en la mesa del numero de players correspondiente, se jugara la partida y Al finalizar las fichas de los jugadores se actualizaran dependiendo si han ganado fichas o perdido.
Una vez terminada la partida se volvera a el lobby
![image](https://i.imgur.com/4LAryGt.png)

- specs no funcionals (entre d'altres: llenguatges utilitzats, frameworks, serveis de producció, etc.)
C# para el juego junto con PUNv2 (Photon es un frame de desarrollo de juegos multijugador en tiempo real que es rápido, ágil y flexible. Consta de un servidor y múltiples SDK de cliente para las principales plataformas.)
JavaScript para la API
- wireframes (vistes)
Login
![image](https://imgur.com/qmtgRRK.png)
Lobby
![image](https://imgur.com/EREmc8e.png)
Table
![image](https://imgur.com/Bs8Uw5P.png)
- specs funcionals = backlog - sprints (4)

