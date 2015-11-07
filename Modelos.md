## CouchType
### Descripcion 
Tabla con los tipos de couch disponibles para ser asignados a un hospedaje.
### Datos
* ID **(IMPLICITO)**
* _name_ (Nombre)

### Datos precargados
* Nombre = default


## Couch
### Descripcion
Tabla con los datos que contiene un couch.
### Datos
* _name_ (Nombre)
* _couchTypeID_ (ID de couchType)
* ID de User **(IMPLICITO)**
* _description_ (Descripcion)
* _location_ (Locación)
* _dateBegin_ (Franja horaria - Comienzo)
* _dateEnd_ (Franja horaria - Fin)
* _maxHosts_ (Cantidad de huespedes)
* _image_ (Imagen)


## User
### Descripcion
Tabla con los datos que contiene un usario.
### Datos
* _name_ (Nombre)
* _lastName_ (Apellido)
* _mail_ (Mail)
* _password_ (Contraseña)
* _admin_ (Es administrador?)
* _premium_ (Es premium?)

### Datos opcionales
* Telefono