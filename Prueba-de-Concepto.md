# Funcionalidades

- Crear un trip.
- Configurar un trip.
---

# Casos de uso
![Image text](https://github.com/my-trips/doc/blob/master/images/POC-Diagrama-de-casos-de-uso.png)

---

# Especificación de Casos de uso

**Caso de uso: Crear viaje**

El usuario carga los destinos que quiere visitar junto a la fecha de inicio y fin de su viaje.  
El sistema crea el viaje, carga el itinerario de actividades de cada día, almacena el viaje y lo devuelve.

**Caso de uso: Configurar viaje**

El usuario selecciona el viaje que quiere configurar.  
El sistema le devuelve el viaje correspondiente.

- Cambiar Transporte

El usuario cambia el tipo de transporte que va usar en uno de los tramos de la ruta.  
El sistema almacena el cambio del viaje y lo devuelve.

- Cambiar Noches

El usuario cambia la cantidad de noches en un destino de la ruta.  
El sistema realiza el cambio del viaje y lo devuelve.

- Ver Itinerario 

El usuario quiere ver el itinerario del viaje.  
El sistema le devuelve el itinerario sugerido de cada día de su viaje.

- Ver Mapa

El usuario quiere ver el viaje en el mapa.  
El sistema le devuelve la ruta del viaje en un mapa.
