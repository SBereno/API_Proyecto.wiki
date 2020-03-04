# Bienvenido a la API del proyecto "Game Tracker"!
### Descripción 
Esta API se encargará de hacer de mediador entre la aplicación de escritorio y la base de datos MongoDB.

### Funciones
La API ofrecerá los siguientes servicios:
* Login de usuarios.
* Signup de nuevos usuarios.
* Obtener lista de usuarios y sus juegos.
* Control de roles de usuario.
* Modificar campos de un usuario (nombre y contraseña).
* Eliminar usuarios.
* Protección de servicios mediante token JWT y rol.

### Servidor
La API estará hosteada por Heroku. Actualmente, la URL del proyecto es: https://agile-bastion-74855.herokuapp.com

### Servicios Activos
| TIPO DE SERVICIO | URL |
| --- | --- |
| GET | https://agile-bastion-74855.herokuapp.com/users/login | 
| POST | https://agile-bastion-74855.herokuapp.com/users/signup |
| DELETE| https://agile-bastion-74855.herokuapp.com/users/delete (token requerido) |
| GET | https://agile-bastion-74855.herokuapp.com/users/myProfile |
| GET | https://agile-bastion-74855.herokuapp.com/users/list (token requerido) |