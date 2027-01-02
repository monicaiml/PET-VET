# PET-VET 🐾

## 📋 Descripción

PET-VET es un proyecto personal de desarrollo de una aplicación web para la gestión de una clínica veterinaria, creado como parte de mi formación en Desarrollo de Aplicaciones Web (DAW).

El objetivo es desarrollar una aplicación que permita gestionar de forma organizada la información de clientes, animales, veterinarios, citas y facturas de una clínica veterinaria.

## 🛠️ Tecnologías utilizadas

### Backend y base de datos

- **Java:** desarrollo de la lógica de la aplicación mediante programación orientada a objetos.
- **PostgreSQL:** gestión de la base de datos.
- **JDBC:** conexión entre Java y PostgreSQL.

### Diseño y maquetación

- **UML:** diseño y representación de la estructura del sistema.
- **Figma:** diseño de interfaces, componentes y mockups.
- **HTML5:** estructuración de las vistas.
- **CSS3:** diseño y maquetación de las interfaces.
- **Framework CSS propio:** organización de los elementos mediante una cuadrícula de 12 columnas y Flexbox.

### Frontend (planificado)

- **Vue 3:** desarrollo de la interfaz web.
- **Vite:** herramienta de desarrollo y construcción del frontend.

## 📁 Estructura del proyecto

```text
PET-VET/
├── backend/       # Código fuente Java y biblioteca JDBC
├── database/      # Script SQL y diagrama entidad-relación
├── docs/          # Documentación del proyecto, diseño y diagramas UML
└── frontend/      # Espacio reservado para el frontend
```

## ⚙️ Funcionalidades actuales

El backend dispone de un menú de consola que permite realizar operaciones sobre los clientes almacenados en PostgreSQL:

- Consultar clientes.
- Insertar nuevos clientes.
- Actualizar el teléfono de un cliente.
- Eliminar clientes.
- Salir del programa desde el menú principal.

Además, el proyecto cuenta con clases Java para representar clientes, veterinarios, animales, citas y facturas.

## 📚 Documentación

La carpeta `docs/` contiene la documentación del proyecto, organizada en diferentes apartados:

- **Diseño:** identidad visual, componentes, maquetación, ejercicios de boxifying y mockups de las interfaces.
- **UML:** diagramas de clases y documentación de las relaciones entre ellas.

También incluye los siguientes documentos:

- `01-idea.md`: idea y objetivo del proyecto.
- `02-requisitos.md`: requisitos funcionales y no funcionales.
- `03-basedatos.md`: diseño de la base de datos.
- `04-modelodatos.md`: modelo de datos en Java.
- `05-decisiones.md`: decisiones tomadas durante el desarrollo.

### Primera maquetación de la vista de detalle

Como parte del diseño de PET-VET, he realizado una primera maquetación de la vista de detalle de cliente utilizando HTML5, CSS3 y un framework CSS propio.

Esta primera versión sirve como referencia visual para el futuro desarrollo de la interfaz de la aplicación.

- [Documentación de la maquetación](docs/diseno/maquetacion/maquetacion-vista-detalle-cliente.md)
- [Código fuente de la maquetación](https://github.com/monicaiml/Maquetacion-framework-CSS)
- [Ver vista publicada en GitHub Pages](https://monicaiml.github.io/Maquetacion-framework-CSS/)

## 🚧 Estado del proyecto

PET-VET se encuentra en desarrollo.

Actualmente cuenta con una base de datos PostgreSQL, un backend desarrollado en Java, conexión mediante JDBC y documentación de diseño y análisis del proyecto.

También dispone de una primera maquetación de la vista de detalle de cliente, que servirá como referencia para el futuro desarrollo del frontend.

El siguiente paso será desarrollar el frontend con Vue 3 y Vite para avanzar hacia una aplicación web completa.

## 👩‍💻 Autora

Proyecto personal desarrollado como parte de mi formación en Desarrollo de Aplicaciones Web (DAW).
