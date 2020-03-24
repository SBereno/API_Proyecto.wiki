# Bienvenido a la API del proyecto "Game Tracker"!
### Descripción 
Esta API se encargará de hacer de mediador entre la aplicación de escritorio y la base de datos MongoDB.

### Funciones
La API ofrecerá los siguientes servicios:
* Login de usuarios.
* Signup de nuevos usuarios.
* Obtener lista de usuarios y sus juegos.
* Control de roles de usuario.
* Modificar campos de un usuario (nombre, contraseña y juegos).
* Eliminar usuarios.
* Protección de servicios mediante token JWT y rol.

### Servidor
La API estará hosteada por Heroku. Actualmente, la URL del proyecto es: 
https://game-tracker-api.herokuapp.com

### Servicios
| TIPO DE SERVICIO | URL |
| --- | --- |
| POST | https://game-tracker-api.herokuapp.com/users/login | 
| POST | https://game-tracker-api.herokuapp.com/users/signup |
| DELETE| https://game-tracker-api.herokuapp.com/users/delete (token requerido) |
| POST | https://game-tracker-api.herokuapp.com/users/myProfile |
| GET | https://game-tracker-api.herokuapp.com/users/list (token requerido) |
| PUT | https://game-tracker-api.herokuapp.com/users/update |
| POST | https://game-tracker-api.herokuapp.com/users/addGames |
| DELETE | https://game-tracker-api.herokuapp.com/users/deleteGames |
| PUT | https://game-tracker-api.herokuapp.com/users/updateGames |