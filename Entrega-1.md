# Funcionalidades

- Registrar Usuario
- Ingresar Usuario
- Eliminar Viaje
- Cambiar Noches
- Modificar Transporte
- CRUD Actividad.

---

# Casos de uso
![Image text](https://github.com/my-trips/doc/blob/master/images/Entrega-1-Diagrama-de-Casos-de-Uso.png)

---

# Especificación de Casos de uso

**Caso de uso: Registrar usuario**

El usuario carga sus datos para poder registrarse en el sistema.
El sistema valida los datos, crea el usuario, lo guarda y lo devuelve con permisos para configurar viajes.

**Caso de uso: Ingresar usuario**

El usuario carga sus datos para acceder al sistema.
El sistema valida los datos y lo devuelve con sus permisos.

**Caso de uso: Borrar Viaje**

El usuario ingresa al sistema y elige el viaje que quiere eliminar.
El sistema valida que se pueda borrar el viaje, lo borra y le devuelve al usuario sus viajes sin ese viaje.

**Caso de uso: Cambiar Noches**

El usuario cambia la cantidad de noches de un destino.
El sistema realiza el cambio, lo guarda y lo devuelve.

**Caso de uso: Modificar Transporte**

El usuario modifica las fechas de inicio y fin de un transporte entre destinos.
El sistema realiza el cambio tanto en el transporte como en los destinos, los guarda y lo devuelve.

- Costo  

El usuario modifica el costo de un transporte entre destinos.  
El sistema realiza el cambio y actualiza el costo total del viaje, lo guarda y lo devuelve.

**Caso de uso: CRUD Actividad**

El usuario CRUD una actividad para un día de un destino del viaje.  
El sistema realiza el cambio, lo CRUD y lo devuelve.