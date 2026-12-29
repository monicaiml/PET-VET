
# Style Tile de PET-VET

## 1. Identidad visual

Antes de elegir el logotipo, he consultado Canva y Dribbble para inspirarme y ver diferentes diseños de logotipos relacionados con el sector veterinario.

<img src="img/15.png" width="500">

<img src="img/16.png" width="500">

<img src="img/17.png" width="500">

He elegido el nombre PET-VET y un logotipo con una huella de animal como elemento principal. Debajo aparece el texto «Clínica Veterinaria», para que se entienda la finalidad del proyecto.

He buscado un diseño sencillo, moderno y profesional, que transmita confianza, cercanía y cuidado de los animales.

Para crear el logotipo he utilizado inteligencia artificial, indicando el nombre, los elementos gráficos y el estilo que quería conseguir.

<img src="img/14.png" width="500">

### Prompt utilizado para generar el logotipo

Diseña un logotipo elegante, sencillo y profesional para una clínica veterinaria llamada PET-VET. Utiliza una huella de animal como elemento gráfico principal. El diseño debe ser minimalista, limpio y moderno, evitando un estilo infantil o demasiado recargado. Utiliza una combinación de verde suave y gris oscuro. El texto debe mostrar PET-VET y debajo Clínica Veterinaria.

## 2. Colores

Para elegir los colores he utilizado Coolors y he comparado distintas opciones hasta quedarme con la paleta A.

He elegido tonos verdes porque los relaciono con la naturaleza, el bienestar y el cuidado de los animales. También he incluido blanco y gris para que la interfaz tenga un aspecto limpio y ordenado.

La paleta definitiva está formada por cinco colores:

| Color           | Código HEX | Uso previsto                                            |
| --------------- | ---------- | ------------------------------------------------------- |
| Verde principal | `#6B8E6B`  | Elementos destacados y detalles visuales                |
| Blanco          | `#FFFFFF`  | Fondo principal                                         |
| Gris claro      | `#D9D9D9`  | Superficies y fondos secundarios                        |
| Verde oscuro    | `#3F5F45`  | Texto principal y elementos que necesitan más contraste |
| Gris medio      | `#8A8A8A`  | Bordes, separadores y elementos gráficos secundarios    |

Paleta A
<img src="img/18.png" width="500">

Paleta B
<img src="img/19.png" width="500">

Paleta C
<img src="img/20.png" width="500">

### Comprobación del contraste

También he utilizado WebAIM Contrast Checker para comprobar el contraste de algunas combinaciones de colores.

Los resultados obtenidos han sido:

* `#3F5F45` sobre blanco: contraste de **7,15:1**, adecuado para texto normal y texto grande según WCAG AA.
* `#6B8E6B` sobre blanco: contraste de **3,67:1**. No alcanza el mínimo recomendado para texto normal, por lo que conviene reservarlo para elementos visuales o texto grande.
* `#8A8A8A` sobre blanco: contraste de **3,45:1**. Tampoco alcanza el mínimo recomendado para texto normal, así que se utilizará principalmente en bordes, separadores y elementos gráficos secundarios.

Para los botones con texto blanco, es mejor utilizar el verde oscuro `#3F5F45` como fondo, ya que ofrece un contraste mayor que el verde principal.

<img src="img/32.png" width="500">

<img src="img/33.png" width="500">

<img src="img/34.png" width="500">

## 3. Tipografía

Para elegir la tipografía he comparado tres familias: Inter, Nunito Sans y Montserrat. He consultado sus ejemplos en Google Fonts

Finalmente, he elegido Montserrat porque tiene un estilo moderno y limpio, y permite diferenciar los títulos del resto del contenido.

He establecido la siguiente jerarquía tipográfica:

| Elemento       | Tamaño aproximado | Peso    |
| -------------- | ----------------: | ------- |
| Títulos        |          28–32 px | 600–700 |
| Subtítulos     |          20–24 px | 600     |
| Texto normal   |             16 px | 400     |
| Texto auxiliar |             14 px | 400     |

Esta organización permite destacar la información importante y mantener una lectura cómoda en las diferentes pantallas de la aplicación.

<img src="img/21.png" width="500">

<img src="img/22.png" width="500">

<img src="img/23.png" width="500">

## 4. Iconografía

Para los iconos he comparado Font Awesome y Lucide Icons

Finalmente, he elegido Lucide Icons porque sus iconos tienen un estilo sencillo y fácil de reconocer. Además, encajan con la imagen limpia que quiero conseguir para PET-VET.

He seleccionado iconos relacionados con las funciones principales de una clínica veterinaria:

* Usuario, para representar a los clientes.
* Huella o mascota, para identificar la información de los animales.
* Calendario, para las citas.
* Documento, para la información administrativa.
* Búsqueda, para localizar registros.
* Edición y eliminación, para las acciones sobre los datos.
* Notificaciones, para recordatorios.

<img src="img/24.png" width="500">

<img src="img/25.png" width="500">

<img src="img/26.png" width="500">

## 5. Componentes de la interfaz

Para decidir cómo organizar los componentes he tomado como referencia Material Design 3

Los componentes principales que he seleccionado son:

* **Botones:** para confirmar acciones, guardar cambios o cancelar operaciones.
* **Campos de formulario:** para introducir y editar información.
* **Tarjetas:** para agrupar información relacionada, por ejemplo, datos de clientes, mascotas o citas.
* **Alertas y mensajes:** para informar sobre acciones realizadas o errores.

<img src="img/27.png" width="500">

<img src="img/28.png" width="500">

<img src="img/29.png" width="500">

<img src="img/30.png" width="500">


## 6. Espaciado y formas

Para definir los espacios entre los elementos he consultado la guía de Material Design 3.

He elegido:

* **8 px:** separación entre elementos pequeños.
* **16 px:** separación habitual dentro de formularios y componentes.
* **24 px:** separación entre grupos de elementos.
* **32 px:** separación entre secciones.

En cuanto a las formas, he optado por bordes discretos, esquinas ligeramente redondeadas y sombras suaves cuando sean necesarias. Así se pueden diferenciar las tarjetas y los campos sin recargar el diseño.

<img src="img/31.png" width="500">

## 7. Style Tile final

Para reunir todas las decisiones visuales he creado un Style Tile final con ayuda de inteligencia artificial.

En él aparecen el logotipo de PET-VET, la paleta de colores, la tipografía Montserrat, los iconos, los componentes principales y ejemplos de espaciado y formas.

El objetivo es tener una referencia visual que permita mantener el mismo estilo al diseñar las diferentes pantallas de la aplicación. El resultado se ha revisado para comprobar que encaje con las decisiones tomadas durante el proceso.

<img src="img/35.png" width="500">

### Prompt utilizado para generar el Style Tile

Crea un Style Tile para una aplicación web de gestión de una clínica veterinaria llamada PET-VET.

El diseño debe ser limpio, ordenado, moderno y profesional, pensado para una aplicación web de gestión veterinaria. Debe transmitir confianza, cercanía, cuidado y profesionalidad, evitando un estilo infantil o excesivamente decorativo.

Utiliza el logotipo de PET-VET basado en una huella de animal, acompañado del texto “PET-VET” y “Clínica Veterinaria”.

Utiliza EXCLUSIVAMENTE esta paleta de colores y respeta exactamente sus códigos HEX:

* #6B8E6B — color principal.
* #FFFFFF — fondo principal.
* #D9D9D9 — superficies y zonas secundarias.
* #3F5F45 — color secundario y texto principal.
* #8A8A8A — elementos secundarios, bordes y separadores.

La tipografía principal debe ser Montserrat. Muestra ejemplos visuales de:

* Título.
* Subtítulo.
* Texto normal.
* Texto auxiliar.

Utiliza iconos lineales coherentes con el estilo de Lucide Icons. Incluye ejemplos relacionados con una clínica veterinaria y su gestión, como usuario, mascota/huella, calendario, factura, búsqueda, editar, eliminar y notificaciones.

Incluye ejemplos de los principales componentes de la interfaz:

* Botones.
* Campos de formulario.
* Tarjetas.
* Alertas o mensajes.



Incluye también una pequeña referencia visual al sistema de espaciado y a las características de forma utilizadas: separación entre elementos, padding, bordes, esquinas ligeramente redondeadas y sombras muy suaves.

La composición debe parecer un Style Tile de diseño web y debe mostrar claramente la relación entre identidad visual, colores, tipografía, iconografía y componentes.

No añadas colores, tipografías, iconos ni elementos decorativos que contradigan las decisiones indicadas. No inventes nuevos códigos HEX. Mantén una composición clara, equilibrada y profesional.

## 8. Fuentes consultadas

### Guías de la UPV

* [Guía de Comunicación de la UPV](https://www.upv.es/comu/nueva-imagen/). Incluye el manual de identidad visual corporativa y referencias para mantener una imagen coherente.
* [Guía de Comunicación de la UPV en PDF](https://www.upv.es/comu/nueva-imagen/Guia-de-comunicacion_UPV-2023.pdf). Documento consultado como referencia para la identidad visual, el uso de imágenes y el diseño de contenidos web.
* [Sistema de Identidad Visual Corporativa de la UPV](https://www.upv.es/entidades/acom/gestion-marca-identidad-visual-corporativa-2/sistema-de-identidad-visual-corporativa-upv/). Información sobre la coherencia de una identidad visual.


### Identidad visual

* [Dribbble — Logotipos veterinarios](https://dribbble.com/tags/veterinary-logo). Referencia visual para observar propuestas relacionadas con el sector veterinario.
* [Canva](https://www.canva.com/). Herramienta de diseño gráfico y referencia visual.

### Colores

* [Coolors](https://coolors.co/). Herramienta utilizada para explorar y seleccionar la paleta de colores.
* [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/). Herramienta utilizada para comprobar el contraste de las combinaciones de colores.

### Tipografía

* [Google Fonts](https://fonts.google.com/). Biblioteca consultada para comparar las familias tipográficas.


### Iconografía

* [Lucide Icons](https://lucide.dev/icons/). Biblioteca de iconos seleccionada.
* [Font Awesome](https://fontawesome.com/icons). Biblioteca consultada para comparar alternativas.

### Componentes y espaciado

* [Material Design 3 — Botones](https://m3.material.io/components/buttons/overview).
* [Material Design 3 — Campos de texto](https://m3.material.io/components/text-fields/overview).
* [Material Design 3 — Tarjetas](https://m3.material.io/components/cards/overview).
* [Material Design 3 — Diseño y distribución](https://m3.material.io/foundations/layout).
