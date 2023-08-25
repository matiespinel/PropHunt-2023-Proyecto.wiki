# Mati:
Me estoy encargando de la capacidad multiplayer y el tema de los bandos si sos prop o cazador, la capacidad multiplayer de las salas y la lobby ya funciona, hay un mínimo de 2 jugadores, en cuestión de repartija de roles se me ocurren 2 cosas: 1 a base de un enum que antes de empezar la partida a cada jugador se le asignen los roles de forma aleatoria o en la lobby se seleccionan los roles predefinidos(estos roles predefinidos tendrían que ser más props que cazadores pero debería de haber un mínimo de 1 cazador para empezar)
### ya anda
se aparece bien en la partida , el problema es cuando apareces es que te caes repentinamente (para mi es un problema con el collider del piso), Ahora voy a enfocarme en el desarrollo de la escena cuando arranca el juego, tambien falta el tema del HUD por personita (por ahora nda mas ves tu nombre pero seria bueno poder ver ti vida y el tiempo restante de partida)
# Gonza:
- disparo de arma hecho
- controlador 3d mueve hacia todos lados excepto saltar(en caso de ser animation state controller sera incluido en el script)
- apuntado con arma mejorado, ahora el cuerpo acompaña el movimiento de mirar alrededor para evitar bugs visuales.
- Ik foot implementado
- Falta mejorar controlador de prop
- 3dcameramanager puede ser sometido a cambios. falta el manager que instancia a ambos equipos
- Soundmanager hecho
- Falta desarrollar la escena de arte


## Objetivos semanales
### Mati: HUD individual por player, fin de partida 