# Decisiones del proyecto

## Decisión 1 - Nombre del proyecto

### Decisión

El proyecto se llamará `PET-VET`.

### Motivo

Este nombre identifica la temática de la aplicación, centrada en la gestión de una clínica veterinaria.

## Decisión 2 - Lenguaje de programación

### Decisión

Se utilizará Java para desarrollar la parte principal de la aplicación.

### Motivo

Java permite representar los elementos de la clínica mediante clases y objetos, aplicando conceptos de programación orientada a objetos.

## Decisión 3 - Sistema de gestión de base de datos

### Decisión

Se utilizará PostgreSQL como sistema de gestión de bases de datos relacionales.

### Motivo

Permite almacenar de forma permanente la información de clientes, veterinarios, animales, citas y facturas.

## Decisión 4 - Uso de JDBC y del driver de PostgreSQL

### Decisión

Se utilizará JDBC junto con el driver de PostgreSQL para conectar la aplicación Java con la base de datos.

### Motivo

Esta tecnología permite ejecutar consultas SQL desde Java para consultar y modificar la información almacenada.

## Decisión 5 - Separación de la configuración de la base de datos

### Decisión

Los datos necesarios para establecer la conexión con PostgreSQL se almacenarán en el archivo `db.properties`, separado del código Java.

### Motivo

Esta separación facilita la modificación de los datos de conexión sin tener que cambiar el código de la aplicación.

## Decisión 6 - Uso de una clase abstracta Persona

### Decisión

Se ha creado una clase abstracta llamada `Persona`, de la que heredan las clases `Cliente` y `Veterinario`.

### Motivo

Esta estructura permite compartir los datos comunes de las personas, como el nombre, el apellido y el DNI, evitando repetir los mismos atributos en ambas clases.

## Decisión 7 - Uso de la interfaz IPagable

### Decisión

Se ha creado la interfaz `IPagable`, que define el método `calcularPrecio()`, implementado por la clase `Factura`.

### Motivo

Esta interfaz permite establecer un método común para calcular el importe de los elementos que implementen este comportamiento.

## Estado del documento

**Versión:** 1.0

**Estado:** Completado