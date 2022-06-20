# Funcionalidades

- Registrar Usuario
- Configurar Trip
- Copiar Trip
- Buscar Destino
---

# Casos de uso
![Image text](https://github.com/my-trips/doc/blob/master/images/Entrega-2-Diagrama-de-Casos-de-Uso.png)

---

# Especificación de Casos de uso

### Caso de uso: Registrar usuario

El usuario carga sus datos para poder registrarse en el sistema.  
El sistema valida los datos, crea el usuario y lo guarda.

### Caso de uso: Configurar Trip

- Publicar Viaje

El usuario selecciona el viaje a publicar.  
El sistema realiza el cambio, lo guarda y lo devuelve.

- CRUD Estadia 

El usuario CRUD una estadia para un día de un destino del viaje.  
El sistema realiza el cambio, lo CRUD y lo devuelve.

- Ver itinerario de un día en Mapa.

El usuario selecciona un dia del viaje, para poder ver el itinerario de ese dia en el mapa.  
El sistema buscar el itinerario de un dia, , realiza el cambio, lo CRUD y lo devuelve.

### Caso de uso: Copiar Trip

El usuario modifica el detalle del trasporte. El sistema realiza el cambio tanto en el transporte como en los destinos,
 los guarda y lo devuelve.

### Caso de uso: Buscar Destino

El usuario CRUD una actividad para un día de un destino del viaje.  
El sistema realiza el cambio, lo CRUD y lo devuelve.