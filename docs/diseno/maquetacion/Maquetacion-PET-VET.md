---
layout: default
---
# A9. Maquetación de las vistas de la aplicación PET-VET

## 0. Enlaces del proyecto

**Proyecto A9:**

[Ver código fuente del Actividad 9  en GitHub](https://github.com/iesgrao-daw-2627/isamarlop2-ud2-s2-a9)

**Repositorio de implementación:**

[Ver código fuente de PET-VET-DIW-A9 en GitHub](https://github.com/iesgrao-daw-2627/isamarlop2-ud2-s2-a9)

**Proyecto publicado:**

[Ver PET-VET en GitHub Pages](https://monicaiml.github.io/PET-VET-DIW-A9/)

## 1. Objetivo

En esta actividad he maquetado dos vistas de una aplicación de gestión veterinaria llamada PET-VET:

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