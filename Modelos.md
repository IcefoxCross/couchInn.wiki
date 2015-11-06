## CouchType
### Descripcion 
Tabla con los tipos de couch disponibles para ser asignados a un hospedaje.
### Datos
* ID **(IMPLICITO)**
* Nombre

### Datos precargados
* Nombre = default


## Couch
### Descripcion
Tabla con los datos que contiene un couch.
### Datos
* Nombre
* ID de couchType
* ID de User **(IMPLICITO)**
* Descripcion
* Locación
* Franja horaria
* Cantidad de huespedes
* Imagen


## User
### Descripcion
Tabla con los datos que contiene un usario.
### Datos
* Nombre
* Apellido
* Mail
* Contraseña
* Es administrador?
* Es premium?

### Datos opcionales
* Telefono