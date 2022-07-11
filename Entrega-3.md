# Funcionalidades

- Registrar Usuario
- Configurar Viaje
- Copiar Viaje
- Buscar Destino
- Modificar Usuario

## App Mobile

- Login
- Listar Viajes
- Configurar Viaje

---
# Diagrama de Casos de uso

![Image text](https://github.com/my-trips/doc/blob/master/images/Entrega-3-Diagrama-de-Casos-de-Uso.png)

---
# Casos de uso


### Caso de uso: Modificar Usuario

El usuario quiere editar sus datos personales.  
El sistema valida y actualiza los datos.

### Caso de uso: Configurar Viaje

* Ver el viaje en el calendario

El usuario quiere ver el viaje en el calendario.  
El sistema organiza la información y la devuelve en el calendario.

* Crear viaje configurando fechas y destinos

El usuario ingresa los destinos y las fechas de entrada y salida de cada destino para poder crear un viaje.  
El sistema crea el viaje con los datos que ingreso el usuario, lo guarda y lo devuelve.

### App mobile (Android y IOS):

### Caso de uso: Login

El usuario carga sus datos para poder ingresar en el sistema.  
El sistema valida los datos y permite que ingrese.

### Caso de uso: Configurar Viaje

* Listar viajes.

El usuario quiere ver sus viajes.  
El sistema muestra los viajes que tiene creado el usuario.

* Mostrar detalle de todo el viaje.

El usuario quiere ver el detalle de un viaje. 
El sistema devuelve todo el detalle del viaje.

* Ver viajes offline (se guarda en el dispositivo)

El usuario quiere ver un viaje sin acceso a internet. 
El sistema muestra los viajes que tiene guardados.

* Marcar una actividad como hecha (funciona también offline)

El usuario quiere marcar las actividades que realiza en cada dia. 
El sistema realiza el cambio, lo guarda y lo devuelve.

* Servicio en background que sincroniza las modificaciones cuando tiene conexion internet.