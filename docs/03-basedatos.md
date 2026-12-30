# Diseño de la base de datos

## Objetivo

Establecer la estructura de la base de datos de PET-VET, definiendo qué información se almacenará sobre las personas, los clientes, los veterinarios, los animales, las citas y las facturas, y cómo se relacionarán estos datos.

La información se organizará en seis tablas relacionadas entre sí, que permitirán almacenar y gestionar los datos de la clínica veterinaria de forma organizada.

## Tabla persona

La tabla `persona` almacenará los datos personales comunes de los clientes y veterinarios.

## Descripción de los campos

### id

- Identifica de forma única cada persona registrada.
- Es un campo obligatorio y clave primaria.
- Su valor será generado automáticamente por la base de datos.
- Su tipo de dato será `SERIAL`.

### nombre

- Almacena el nombre de la persona.
- Es un campo obligatorio.
- Su valor será introducido por el usuario.
- Su tipo de dato será `VARCHAR(50)`.

### apellido

- Almacena el apellido de la persona.
- Es un campo obligatorio.
- Su valor será introducido por el usuario.
- Su tipo de dato será `VARCHAR(50)`.

### dni

- Almacena el documento de identidad de la persona.
- Es un campo obligatorio.
- No permite valores duplicados.
- Su tipo de dato será `VARCHAR(20)`.

## Tabla cliente

La tabla `cliente` almacenará la información específica de las personas que tienen el rol de cliente de la clínica veterinaria.

## Descripción de los campos

### id

- Identifica al cliente.
- Es un campo obligatorio y clave primaria.
- También es una clave foránea que referencia al campo `id` de la tabla `persona`.
- Su tipo de dato será `INTEGER`.

### telefono

- Almacena el número de teléfono del cliente.
- Es un campo obligatorio.
- Su valor será introducido por el usuario.
- Su tipo de dato será `VARCHAR(20)`.

## Tabla veterinario

La tabla `veterinario` almacenará la información específica de los profesionales que trabajan en la clínica.

## Descripción de los campos

### id

- Identifica al veterinario.
- Es un campo obligatorio y clave primaria.
- También es una clave foránea que referencia al campo `id` de la tabla `persona`.
- Su tipo de dato será `INTEGER`.

### especialidad

- Indica la especialidad del veterinario.
- Es un campo obligatorio.
- Su valor será introducido por el usuario.
- Su tipo de dato será `VARCHAR(50)`.

## Tabla animal

La tabla `animal` almacenará la información de los animales registrados en la clínica y el cliente al que pertenece cada uno.

## Descripción de los campos

### id

- Identifica de forma única cada animal registrado.
- Es un campo obligatorio y clave primaria.
- Su valor será generado automáticamente por la base de datos.
- Su tipo de dato será `SERIAL`.

### nombre

- Almacena el nombre del animal.
- Es un campo obligatorio.
- Su valor será introducido por el usuario.
- Su tipo de dato será `VARCHAR(50)`.

### especie

- Indica la especie del animal.
- Es un campo obligatorio.
- Su valor será introducido por el usuario.
- Su tipo de dato será `VARCHAR(50)`.

### raza

- Indica la raza del animal.
- Es un campo obligatorio.
- Su valor será introducido por el usuario.
- Su tipo de dato será `VARCHAR(50)`.

### cliente_id

- Identifica al cliente propietario del animal.
- Es un campo obligatorio y clave foránea.
- Hace referencia al campo `id` de la tabla `cliente`.
- Su tipo de dato será `INTEGER`.

## Tabla cita

La tabla `cita` almacenará las citas de la clínica veterinaria, incluyendo su fecha, hora, cliente y veterinario asignado.

## Descripción de los campos

### id

- Identifica de forma única cada cita.
- Es un campo obligatorio y clave primaria.
- Su valor será generado automáticamente por la base de datos.
- Su tipo de dato será `SERIAL`.

### fecha

- Indica el día en el que se realizará la cita.
- Es un campo obligatorio.
- Su valor será introducido por el usuario.
- Su tipo de dato será `DATE`.
- No permite fechas anteriores al día actual.

### hora

- Indica la hora de la cita.
- Es un campo obligatorio.
- Su valor será introducido por el usuario.
- Su tipo de dato será `TIME`.

### cliente_id

- Identifica al cliente que solicita la cita.
- Es un campo obligatorio y clave foránea.
- Hace referencia al campo `id` de la tabla `cliente`.
- Su tipo de dato será `INTEGER`.

### veterinario_id

- Identifica al veterinario asignado a la cita.
- Es un campo obligatorio y clave foránea.
- Hace referencia al campo `id` de la tabla `veterinario`.
- Su tipo de dato será `INTEGER`.

## Tabla factura

La tabla `factura` almacenará la información económica correspondiente a las citas de la clínica.

## Descripción de los campos

### id

- Identifica de forma única cada factura.
- Es un campo obligatorio y clave primaria.
- Su valor será generado automáticamente por la base de datos.
- Su tipo de dato será `SERIAL`.

### importe

- Representa el importe de la factura.
- Es un campo obligatorio.
- Su valor será introducido por el usuario.
- Su tipo de dato será `DECIMAL(10,2)`.
- Debe ser mayor que cero.

### cita_id

- Identifica la cita a la que corresponde la factura.
- Es un campo obligatorio y clave foránea.
- Hace referencia al campo `id` de la tabla `cita`.
- No permite valores duplicados, por lo que una cita no puede tener más de una factura.
- Su tipo de dato será `INTEGER`.

## Relaciones entre las tablas

- **Persona y cliente:** el identificador del cliente también corresponde al identificador de una persona.
- **Persona y veterinario:** el identificador del veterinario también corresponde al identificador de una persona.
- **Cliente y animal:** un cliente puede tener varios animales, pero cada animal pertenece a un único cliente.
- **Cliente y cita:** un cliente puede tener varias citas, pero cada cita corresponde a un único cliente.
- **Veterinario y cita:** un veterinario puede atender varias citas, pero cada cita tiene asignado un único veterinario.
- **Cita y factura:** una cita puede tener una factura como máximo, y cada factura corresponde a una única cita.

## Restricciones de integridad

Para mantener la coherencia de los datos se utilizan diferentes restricciones:

- **PRIMARY KEY:** identifica de forma única cada registro.
- **FOREIGN KEY:** establece relaciones entre las tablas.
- **NOT NULL:** obliga a introducir un valor en los campos obligatorios.
- **UNIQUE:** evita valores duplicados en campos como el DNI y el identificador de la cita en la tabla de facturas.
- **CHECK:** establece condiciones para validar los datos, como impedir fechas anteriores al día actual o importes iguales o inferiores a cero.
- **ON DELETE CASCADE:** permite eliminar automáticamente los registros relacionados cuando se elimina el registro principal al que hacen referencia.

## Archivos de la base de datos

Dentro de la carpeta `database` se encuentran los siguientes archivos:

- Archivo SQL con la creación de las tablas, inserción de datos de prueba y consultas.
- Diagrama entidad-relación (ERD) en formato PDF.
- Diagrama entidad-relación (ERD) en formato PNG.

## Estado del documento

**Versión:** 1.0

**Estado:** Completado