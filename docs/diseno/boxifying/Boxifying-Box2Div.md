---
layout: default
---

# A5. Boxifying & box2div

## 0. Enlace al código fuente

Los cuatro archivos HTML se encuentran en el directorio `exercises/ud2/S2/A5/` y se pueden consultar en los siguientes enlaces:

- [login.html](../../../../exercises/ud2/S2/A5/login.html)
- [dashboard.html](../../../../exercises/ud2/S2/A5/dashboard.html)
- [list.html](../../../../exercises/ud2/S2/A5/list.html)
- [detail.html](../../../../exercises/ud2/S2/A5/detail.html)

## 1. Boxifying de las vistas

Para realizar esta actividad he utilizado los cuatro mockups de PET-VET diseñados en la UD1. Mediante Figma he identificado sus contenedores y agrupaciones, utilizando rectángulos de diferentes colores para representar los distintos niveles.

Los colores utilizados son:

- **Rojo:** contenedor general.
- **Naranja:** grandes zonas de la interfaz.
- **Azul:** subdivisiones principales.
- **Verde:** agrupaciones internas.

### 1.1. Login

**Mockup original**

<img src="./img/46.png" alt="Captura 46: Login original" width="1000">

**Boxifying**

<img src="./img/47.png" alt="Captura 47: Login boxificado" width="1000">

He identificado la pantalla completa, la tarjeta central y, dentro de ella, dos agrupaciones principales: la marca PET-VET y el formulario de acceso.

El formulario contiene el título, la descripción, los campos de correo electrónico y contraseña, la aceptación de los términos y el botón de inicio de sesión.

### 1.2. Dashboard

**Mockup original**

<img src="./img/40.png" alt="Captura 40: Dashboard original" width="1000">

**Boxifying**

<img src="./img/41.png" alt="Captura 41: Dashboard boxificado" width="1000">

He dividido la pantalla en la cabecera y el contenido principal. Este último contiene el menú lateral y la zona de contenido.

En la cabecera aparecen la identidad de PET-VET, las notificaciones y el perfil. En el menú lateral se encuentran los accesos a las diferentes secciones. La zona principal incluye el título y las tarjetas de acceso a clientes, animales, citas y facturas.

### 1.3. Listado de clientes

**Mockup original**

<img src="./img/44.png" alt="Captura 44: Listado de clientes original" width="1000">

**Boxifying**

<img src="./img/45.png" alt="Captura 45: Listado de clientes boxificado" width="1000">

He identificado la barra superior, el menú lateral y el área principal. Dentro de esta última se encuentran la cabecera del listado y el panel de gestión.

El panel de gestión se divide en tres agrupaciones: búsqueda y filtros, tabla de clientes e información y paginación.

### 1.4. Detalle de cliente

**Mockup original**

<img src="./img/42.png" alt="Captura 42: Detalle de cliente original" width="1000">

**Boxifying**

<img src="./img/43.png" alt="Captura 43: Detalle de cliente boxificado" width="1000">

He dividido la pantalla en la barra superior, el menú lateral y el área principal. Dentro de esta última se encuentran la cabecera, los datos personales y de contacto, la tarjeta de mascotas, la tarjeta de citas y el historial de visitas.

También he identificado las agrupaciones individuales correspondientes a Luna y Max, las dos citas y las dos visitas del historial.

## 2. Box2div: transformación a HTML

Una vez realizado el boxifying, he trasladado las agrupaciones identificadas a cuatro documentos HTML independientes.

He utilizado elementos `div` anidados y clases descriptivas siguiendo la nomenclatura BEM. No he aplicado CSS ni funcionalidades, ya que el objetivo es representar únicamente la estructura de las vistas.

### 2.1. login.html

La pantalla de acceso se organiza mediante una tarjeta central que contiene la marca PET-VET y el formulario.

**Código HTML:**


<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Login - PET-VET</title>
</head>
<body>
    <div class="login">
        <div class="login__card">
            <div class="login__brand">
                <div class="login__logo">Logo PET-VET</div>
                <div class="login__brand-name">PET-VET</div>
            </div>

            <div class="login__form">
                <div class="login__intro">
                    <div class="login__title">Iniciar sesión</div>
                    <div class="login__description">
                        Accede a tu cuenta de PET-VET.
                    </div>
                </div>

                <div class="login__field">
                    <label for="email">Correo electrónico</label>
                    <input type="email" id="email" placeholder="Correo electrónico">
                </div>

                <div class="login__field">
                    <label for="password">Contraseña</label>
                    <input type="password" id="password" placeholder="Contraseña">
                </div>

                <div class="login__terms">
                    <input type="checkbox" id="terms">
                    <label for="terms">Acepto términos y condiciones</label>
                </div>

                <div class="login__button">
                    <button type="button">Iniciar sesión</button>
                </div>
            </div>
        </div>
    </div>
</body>
</html>


### 2.2. dashboard.html

La vista principal contiene la cabecera, el menú lateral y la zona de contenido con sus cuatro tarjetas de acceso.

**Código HTML:**


<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dashboard - PET-VET</title>
</head>
<body>
    <div class="dashboard">
        <div class="dashboard__header">
            <div class="dashboard__brand">
                <div class="dashboard__logo">Logo PET-VET</div>
                <div class="dashboard__brand-name">PET-VET</div>
            </div>

            <div class="dashboard__actions">
                <div class="dashboard__notifications">Notificaciones</div>
                <div class="dashboard__profile">Perfil</div>
            </div>
        </div>

        <div class="dashboard__main">
            <div class="dashboard__sidebar">
                <div class="dashboard__navigation">
                    <div class="dashboard__nav-item">Inicio</div>
                    <div class="dashboard__nav-item">Clientes</div>
                    <div class="dashboard__nav-item">Animales</div>
                    <div class="dashboard__nav-item">Citas</div>
                    <div class="dashboard__nav-item">Veterinarios</div>
                    <div class="dashboard__nav-item">Facturas</div>
                </div>
            </div>

            <div class="dashboard__content">
                <div class="dashboard__intro">
                    <div class="dashboard__title">Inicio</div>
                </div>

                <div class="dashboard__cards">
                    <div class="dashboard__card">
                        <div class="dashboard__card-icon">Icono clientes</div>
                        <div class="dashboard__card-info">
                            <div class="dashboard__card-title">Clientes</div>
                            <div class="dashboard__card-arrow">Flecha</div>
                        </div>
                    </div>

                    <div class="dashboard__card">
                        <div class="dashboard__card-icon">Icono animales</div>
                        <div class="dashboard__card-info">
                            <div class="dashboard__card-title">Animales</div>
                            <div class="dashboard__card-arrow">Flecha</div>
                        </div>
                    </div>

                    <div class="dashboard__card">
                        <div class="dashboard__card-icon">Icono citas</div>
                        <div class="dashboard__card-info">
                            <div class="dashboard__card-title">Citas</div>
                            <div class="dashboard__card-arrow">Flecha</div>
                        </div>
                    </div>

                    <div class="dashboard__card">
                        <div class="dashboard__card-icon">Icono facturas</div>
                        <div class="dashboard__card-info">
                            <div class="dashboard__card-title">Facturas</div>
                            <div class="dashboard__card-arrow">Flecha</div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</body>
</html>


### 2.3. list.html

El listado de clientes contiene la barra superior, el menú lateral y el área principal. Esta última agrupa la cabecera y el panel de gestión, con la búsqueda, la tabla y la paginación.

**Código HTML:**

<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Listado de clientes - PET-VET</title>
</head>
<body>
    <div class="list">
        <div class="list__topbar">
            <div class="list__brand">
                <div class="list__logo">Logo PET-VET</div>
                <div class="list__brand-name">PET-VET</div>
            </div>

            <div class="list__actions">
                <div class="list__notifications">Notificaciones</div>
                <div class="list__profile">Perfil</div>
            </div>
        </div>

        <div class="list__sidebar">
            <div class="list__navigation">
                <div class="list__nav-item">Inicio</div>
                <div class="list__nav-item">Clientes</div>
                <div class="list__nav-item">Animales</div>
                <div class="list__nav-item">Citas</div>
                <div class="list__nav-item">Veterinarios</div>
                <div class="list__nav-item">Facturas</div>
            </div>
        </div>

        <div class="list__main">
            <div class="list__page-header">
                <div class="list__title">Listado de Clientes</div>
                <div class="list__add-client">Añadir Cliente</div>
            </div>

            <div class="list__management">
                <div class="list__search-filters">
                    <input type="text" placeholder="Buscar cliente...">
                    <label for="search-field">Buscar en</label>
                    <select id="search-field">
                        <option>Todos los campos</option>
                    </select>
                </div>

                <div class="list__table">
                    <div class="list__table-header">
                        <div class="list__table-cell">Nombre</div>
                        <div class="list__table-cell">Teléfono</div>
                        <div class="list__table-cell">Email</div>
                        <div class="list__table-cell">Acciones</div>
                    </div>

                    <div class="list__table-row">
                        <div class="list__table-cell">María García</div>
                        <div class="list__table-cell">612 345 678</div>
                        <div class="list__table-cell">maria.garcia@email.com</div>
                        <div class="list__table-cell">Ver · Editar</div>
                    </div>

                    <div class="list__table-row">
                        <div class="list__table-cell">Carlos López</div>
                        <div class="list__table-cell">625 157 208</div>
                        <div class="list__table-cell">carlos.lopez@email.com</div>
                        <div class="list__table-cell">Ver · Editar</div>
                    </div>

                    <div class="list__table-row">
                        <div class="list__table-cell">Laura Martínez</div>
                        <div class="list__table-cell">644 567 890</div>
                        <div class="list__table-cell">laura.martinez@email.com</div>
                        <div class="list__table-cell">Ver · Editar</div>
                    </div>
                </div>

                <div class="list__pagination">
                    <div class="list__record-count">
                        3 clientes en esta página
                    </div>
                    <div class="list__page-controls">
                        ‹ 1 2 3 4 ›
                    </div>
                </div>
            </div>
        </div>
    </div>
</body>
</html>


### 2.4. detail.html

La vista de detalle organiza los datos personales, las mascotas, las citas y el historial de visitas dentro del área principal.

**Código HTML:**


<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Detalle de cliente - PET-VET</title>
</head>
<body>
    <div class="detail">
        <div class="detail__topbar">
            <div class="detail__brand">
                <div class="detail__logo">Logo PET-VET</div>
                <div class="detail__brand-name">PET-VET</div>
            </div>

            <div class="detail__actions">
                <div class="detail__notifications">Notificaciones</div>
                <div class="detail__profile">Perfil</div>
            </div>
        </div>

        <div class="detail__sidebar">
            <div class="detail__navigation">
                <div class="detail__nav-item">Inicio</div>
                <div class="detail__nav-item">Clientes</div>
                <div class="detail__nav-item">Animales</div>
                <div class="detail__nav-item">Citas</div>
                <div class="detail__nav-item">Veterinarios</div>
                <div class="detail__nav-item">Facturas</div>
            </div>
        </div>

        <div class="detail__main">
            <div class="detail__header">
                <div class="detail__title">Detalle de Cliente</div>
                <div class="detail__edit-button">Editar Cliente</div>
            </div>

            <div class="detail__contact">
                <div class="detail__avatar">Icono de usuario</div>

                <div class="detail__contact-info">
                    <div class="detail__contact-heading">
                        Datos personales y de contacto
                    </div>
                    <div class="detail__name">
                        Nombre: María García
                    </div>
                    <div class="detail__phone">
                        Teléfono: 612 345 678
                    </div>
                    <div class="detail__email">
                        Email: maria.garcia@email.com
                    </div>
                </div>
            </div>

            <div class="detail__pets">
                <div class="detail__pets-header">
                    <div class="detail__pets-title">Mascotas</div>
                    <div class="detail__pets-count">2</div>
                </div>

                <div class="detail__pet">
                    <div class="detail__pet-name">Luna - Perro</div>
                    <div class="detail__pet-info">
                        Raza: Labrador · Edad: 4 años
                    </div>
                </div>

                <div class="detail__pets-divider"></div>

                <div class="detail__pet">
                    <div class="detail__pet-name">Max - Gato</div>
                    <div class="detail__pet-info">
                        Raza: Europeo · Edad: 2 años
                    </div>
                </div>
            </div>

            <div class="detail__appointments">
                <div class="detail__appointments-header">
                    <div class="detail__appointments-title">Citas</div>
                    <div class="detail__appointments-count">2</div>
                </div>

                <div class="detail__appointment">
                    <div class="detail__appointment-date">
                        27/10/2026 — Revisión
                    </div>
                    <div class="detail__appointment-status">
                        Estado: Pendiente
                    </div>
                </div>

                <div class="detail__appointments-divider"></div>

                <div class="detail__appointment">
                    <div class="detail__appointment-date">
                        30/10/2026 — Vacunación
                    </div>
                    <div class="detail__appointment-status">
                        Estado: Confirmada
                    </div>
                </div>
            </div>

            <div class="detail__history">
                <div class="detail__history-title">
                    Historial de visitas
                </div>

                <div class="detail__visit">
                    <div class="detail__visit-date">15/10/2026</div>
                    <div class="detail__visit-description">
                        Revisión de Luna
                    </div>
                </div>

                <div class="detail__visit">
                    <div class="detail__visit-date">10/10/2026</div>
                    <div class="detail__visit-description">
                        Vacunación de Max
                    </div>
                </div>
            </div>
        </div>
    </div>
</body>
</html>