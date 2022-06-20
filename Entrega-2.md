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
El sistema realiza la publicación, lo guarda y lo devuelve.

- CRUD Estadia 

El usuario CRUD una estadía para un día de un destino del viaje.  
El sistema realiza el cambio, lo CRUD y lo devuelve.

- Ver itinerario de un día en Mapa.

El usuario selecciona un día del viaje, para poder ver el itinerario en el mapa.  
El sistema buscar el itinerario de ese día y lo devuelve.

- Buscar Nombre de Aeropuerto

El usuario selecciona un transporte entre 2 destinos del viaje, para poder buscar los nombres de los aeropuertos.  
El sistema realiza la búsqueda y lo devuelve.

- Agregar Colaborador

El usuario selecciona un viaje y carga el email del colaborador, para poder agregarlo al viaje.  
El sistema realiza la búsqueda por email del colaborador, lo agrega, lo guarda y lo devuelve.

- Como Ir de una Actividad a otra

El usuario selecciona un día del viaje que tiene actividades, para poder ver como ir de una a otra.  
El sistema toma las actividades involucradas, realiza la búsqueda de como ir y la devuelve en un mapa.

- Buscar Actividad

El usuario selecciona un día del viaje, para poder agregar una actividad buscándola por su nombre..  
El sistema busca la actividad por su nombre, si ya fue buscada, te devuelve la info completa, si es nuevo, te deja seleccionarlo y lo devuelve.

- Destinos Extra

Falta

- Mejora Rutas

Falta

### Caso de uso: Copiar Trip

El usuario selecciona el viaje que quiere copiar.  
El sistema realiza la copia tanto de los destinos, como del itinerario, las estadías y las actividades del viaje, la guarda y la devuelve.

### Caso de uso: Buscar Destino

El usuario puede buscar un destino por su nombre.  
El sistema realiza la búsqueda y lo devuelve.