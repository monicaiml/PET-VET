---
layout: default
---

# Maquetación de las vistas de la aplicación PET-VET

## 0. Enlaces del proyecto

**Actividad A9:**

[Ver código fuente de la actividad A9 en GitHub](https://github.com/iesgrao-daw-2627/isamarlop2-ud2-s2-a9)

**Repositorio de implementación A9:**

[Ver código fuente de PET-VET-DIW-A9 en GitHub](https://github.com/iesgrao-daw-2627/isamarlop2-ud2-s2-a9)

**Proyecto publicado A9:**

[Ver PET-VET en GitHub Pages](https://monicaiml.github.io/PET-VET-DIW-A9/)

## 1. Objetivo

En la actividad A9 he maquetado dos vistas de una aplicación de gestión veterinaria llamada PET-VET:

- Listado de clientes.
- Detalle de un cliente.

El objetivo ha sido pasar los diseños realizados anteriormente a HTML y CSS, utilizando una estructura clara, estilos reutilizables y un diseño adaptable a diferentes tamaños de pantalla.

## 2. Estructura del proyecto

He organizado el proyecto en los siguientes archivos y carpetas:

```text
A9/
├── index.html
├── listado.html
├── detalle.html
├── css/
│   └── styles.css
├── js/
│   └── checker.js
└── img/
```

El archivo `index.html` funciona como página de entrada y permite acceder a las dos vistas.

He utilizado rutas relativas para enlazar los archivos, de forma que el proyecto pueda funcionar también cuando se publique.

## 3. Maquetación HTML

He utilizado HTML semántico para organizar el contenido. Algunos de los elementos empleados son:

- `header`: cabecera de la aplicación.
- `nav`: navegación entre las vistas.
- `main`: contenido principal.
- `aside`: contenido complementario.
- `section`: agrupación de contenidos relacionados.
- `footer`: pie de página.

También he utilizado encabezados con una jerarquía adecuada y nombres de clases siguiendo la metodología BEM.

BEM permite organizar los nombres de las clases mediante tres partes:

- **Bloque:** componente independiente.
- **Elemento:** parte de un bloque, separado con `__`.
- **Modificador:** variante de un bloque o elemento, separado con `--`.

Por ejemplo: `list__nav-item--active`.

## 4. Estilos CSS y distribución

He utilizado una hoja de estilos compartida para las dos vistas, evitando repetir código.

En CSS he aplicado:

- Reset para eliminar márgenes y rellenos predeterminados.
- `box-sizing: border-box` para facilitar el cálculo de las dimensiones.
- Variables CSS para reutilizar colores.
- Flexbox para organizar los principales elementos de la interfaz.
- Unidades relativas y absolutas según las necesidades.
- Media queries para adaptar el diseño.

Flexbox permite distribuir elementos en filas o columnas y controlar su alineación y separación.

## 5. Diseño responsive

He adaptado las dos vistas a diferentes tamaños de pantalla mediante Flexbox, dimensiones flexibles y media queries.

He comprobado el resultado en estos tamaños:

- Móvil: 375 × 812.
- Tablet: 768 × 1024.
- Escritorio: 1366 × 768.

En móvil, los elementos se reorganizan para aprovechar el espacio disponible. En escritorio se mantiene una distribución más amplia.

## 6. Checker Button

He incorporado un botón Checker en las dos vistas para comprobar visualmente la estructura de los elementos.

Al activarlo, se muestran contornos rojos alrededor de los elementos de la página. Al desactivarlo, los contornos desaparecen.

La funcionalidad se realiza con JavaScript mediante `classList.toggle()` y una clase CSS.

## 7. Capturas del resultado

Las siguientes capturas muestran las dos vistas con el Checker desactivado y activado. He utilizado el mismo tamaño de pantalla en cada pareja para poder comparar los resultados.

### 7.1. Vista de listado

**Checker OFF:** se muestra la vista de listado con su diseño normal.

<img src="./img/86.png" alt="Vista de listado con Checker desactivado" width="800">

**Checker ON:** aparecen los contornos rojos que permiten visualizar los elementos de la estructura HTML.

<img src="./img/87.png" alt="Vista de listado con Checker activado" width="800">

### 7.2. Vista de detalle

**Checker OFF:** se muestra la información del cliente con el diseño normal.

<img src="./img/88.png" alt="Vista de detalle con Checker desactivado" width="800">

**Checker ON:** se muestran los contornos rojos para comprobar la distribución de los elementos.

<img src="./img/89.png" alt="Vista de detalle con Checker activado" width="800">

## 8. Decisiones de diseño

He mantenido una apariencia común en las dos vistas para que la aplicación tenga una identidad visual coherente.

He reutilizado la cabecera, la navegación, los colores y los estilos generales. También he adaptado la distribución de los elementos para que las vistas puedan utilizarse en móvil, tablet y escritorio.

La vista de listado permite consultar los clientes, mientras que la vista de detalle muestra la información de un cliente concreto.

---

# 9. Nueva maquetación de la vista de detalle mediante un framework CSS (A3)

## 9.1. Objetivo

En la actividad A3 de Diseño de Interfaces Web he realizado una nueva maquetación de la vista de detalle de cliente de PET-VET, utilizando el framework CSS que desarrollé anteriormente.

El objetivo ha sido aplicar mi propio sistema de cuadrícula de 12 columnas para organizar los elementos de la página y mantener una estructura clara.

Esta versión sirve como referencia visual para continuar desarrollando la interfaz de PET-VET.

## 9.2. Tecnologías y herramientas utilizadas

Para realizar esta maquetación he utilizado:

- **HTML5:** para estructurar el contenido de la vista.
- **CSS3:** para aplicar los estilos.
- **Framework CSS propio:** para organizar los elementos mediante una cuadrícula de 12 columnas.
- **Flexbox:** para distribuir y alinear los elementos dentro de las filas.

## 9.3. Sistema de cuadrícula de 12 columnas

He utilizado el sistema de cuadrícula de mi framework CSS, desarrollado en la actividad A1.

La clase `.row` permite crear filas utilizando Flexbox y las clases `.col-1` hasta `.col-12` permiten controlar el espacio que ocupa cada elemento.

Por ejemplo:

- `.col-2`: ocupa 2 de las 12 columnas (16,66 %).
- `.col-6`: ocupa la mitad del ancho (50 %).
- `.col-12`: ocupa las 12 columnas (100 %).

He utilizado estas clases para organizar el menú lateral y el contenido principal de la vista.

## 9.4. Organización de los estilos

He separado los estilos del framework de los estilos específicos de la página:

- `framework.css`: contiene el sistema de cuadrícula y los estilos generales del framework.
- `main.css`: contiene los estilos propios de la vista de detalle de cliente.

He enlazado primero `framework.css` y después `main.css`, para poder aplicar los estilos específicos de la página cuando sea necesario.

También he utilizado la metodología BEM para organizar los nombres de las clases CSS y mantener el código más fácil de entender.

## 9.5. Comprobación de la maquetación

He utilizado el Checker Button para comprobar cómo están distribuidos los elementos de la página.

Al activarlo, aparecen contornos rojos que permiten visualizar los límites de los diferentes elementos y revisar la estructura de la maquetación.

**Checker OFF:**

<img src="https://raw.githubusercontent.com/monicaiml/Desarrollo-De-Interfaces-Web/main/docs/ud2/S3/Actividades/img/07-Checker-OFF.png" alt="Vista de detalle de cliente con Checker desactivado en A3" width="800">

**Checker ON:**

<img src="https://raw.githubusercontent.com/monicaiml/Desarrollo-De-Interfaces-Web/main/docs/ud2/S3/Actividades/img/08-Checker-ON.png" alt="Vista de detalle de cliente con Checker activado en A3" width="800">

## 9.6. Enlaces de la maquetación A3

**Repositorio de implementación:**

[Ver código fuente de la maquetación A3 en GitHub](https://github.com/monicaiml/Maquetacion-framework-CSS)

**Proyecto publicado:**

[Ver maquetación A3 en GitHub Pages](https://monicaiml.github.io/Maquetacion-framework-CSS/)

## 9.7. Relación con el desarrollo de PET-VET

Esta nueva maquetación me ha permitido seguir trabajando en la interfaz visual de PET-VET y aplicar los conocimientos adquiridos al desarrollar mi propio framework CSS.

La maquetación todavía no forma parte del frontend definitivo de la aplicación. Más adelante podré utilizarla como referencia para desarrollar los componentes y las vistas mediante Vue 3 y Vite.