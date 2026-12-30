# Requisitos del proyecto

## Requisitos funcionales

La aplicación deberá permitir:

- Registrar clientes con sus datos personales y número de teléfono.
- Consultar el listado de clientes.
- Modificar el teléfono de un cliente.
- Eliminar clientes registrados.
- Representar veterinarios con sus datos personales y especialidad.
- Representar animales con su nombre, especie y raza.
- Relacionar los animales con sus clientes.
- Representar citas con su fecha, hora, cliente y veterinario.
- Generar facturas asociadas a las citas.

## Requisitos no funcionales

El proyecto deberá cumplir los siguientes requisitos:

- Estar desarrollado en Java.
- Utilizar programación orientada a objetos.
- Almacenar la información en una base de datos PostgreSQL.
- Utilizar JDBC y el driver de PostgreSQL para la conexión con la base de datos.
- Mantener los datos de conexión separados del código Java mediante el archivo `db.properties`.

## Funcionalidades futuras

En futuras versiones podrían añadirse las siguientes funcionalidades:

- Una interfaz gráfica para facilitar el uso de la aplicación.
- Gestión completa de animales desde la aplicación.
- Gestión de citas desde el menú principal.
- Consulta y gestión de facturas desde la aplicación.
- Búsqueda de clientes.
- Validación de los datos introducidos por el usuario.

## Estado del documento

**Versión:** 1.0

**Estado:** Completado