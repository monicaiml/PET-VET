# Modelo de datos

## Objetivo

Representar mediante clases y objetos en Java los datos necesarios para gestionar los clientes, veterinarios, animales, citas y facturas de PET-VET.

## Clases del modelo

Las clases de Java permiten crear objetos que representan los elementos principales de la aplicación.

- **Persona:** clase abstracta que contiene los datos comunes de las personas, como nombre, apellido y DNI.
- **Cliente:** representa a los clientes de la clínica. Hereda de `Persona` y también almacena su teléfono y los animales asociados.
- **Veterinario:** representa a los veterinarios. Hereda de `Persona` y contiene su especialidad.
- **Animal:** representa a los animales de los clientes, con su nombre, especie y raza.
- **Cita:** representa una cita e incluye su fecha, hora, cliente, veterinario y factura.
- **Factura:** representa el importe de una factura e implementa la interfaz `IPagable`, que define el método para calcular el precio.

## Relación con la base de datos

Las clases Java representan información que también se almacena en las tablas de PostgreSQL. La correspondencia entre los atributos de Java y los campos de la base de datos es la siguiente:

| Clase Java | Atributo Java | Campo PostgreSQL | Tipo Java | Tipo PostgreSQL |
|---|---|---|---|---|
| `Persona` | `nombre` | `nombre` | `String` | `VARCHAR(50)` |
| `Persona` | `apellido` | `apellido` | `String` | `VARCHAR(50)` |
| `Persona` | `dni` | `dni` | `String` | `VARCHAR(20)` |
| `Cliente` | `telefono` | `telefono` | `String` | `VARCHAR(20)` |
| `Veterinario` | `especialidad` | `especialidad` | `String` | `VARCHAR(50)` |
| `Animal` | `nombre` | `nombre` | `String` | `VARCHAR(50)` |
| `Animal` | `especie` | `especie` | `String` | `VARCHAR(50)` |
| `Animal` | `raza` | `raza` | `String` | `VARCHAR(50)` |
| `Cita` | `fecha` | `fecha` | `String` | `DATE` |
| `Cita` | `hora` | `hora` | `String` | `TIME` |
| `Factura` | `importe` | `importe` | `double` | `DECIMAL(10,2)` |

No todos los campos de la base de datos tienen un atributo equivalente en las clases Java. Por ejemplo, los identificadores (`id`) y las claves externas (`cliente_id`, `veterinario_id` y `cita_id`) están definidos en PostgreSQL, pero no aparecen como atributos en las clases actuales.

## Relaciones entre los objetos

En Java, las relaciones entre los objetos se representan mediante herencia y referencias entre clases:

- `Cliente` y `Veterinario` heredan de `Persona`.
- `Cliente` puede almacenar varios objetos `Animal`.
- `Cita` mantiene referencias a un `Cliente` y un `Veterinario`.
- `Cita` puede generar y mantener una referencia a un objeto `Factura`.

Estas relaciones también tienen su representación en la base de datos mediante claves primarias y claves externas.

## Estado del documento

**Versión:** 1.0

**Estado:** Completado