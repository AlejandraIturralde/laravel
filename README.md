<div align="center">

# 👥 Personas e intereses

### EjemploSeg · Aplicación web con Laravel

Crea una cuenta, registra personas y vincúlalas con sus intereses desde un panel de control.

**`PHP` · `Laravel` · `Blade` · `Tailwind CSS` · `Vite`**

[Presentación](#presentación) · [Galería](#galería) · [Instalación](#instalación) · [Aprendizajes](#aprendizajes)

</div>

---

## Presentación

**EjemploSeg** es una aplicación académica para practicar la autenticación, la validación de formularios y las relaciones entre registros con Laravel.

Las cuentas se utilizan para entrar al sistema. Dentro del panel se registran personas y se les asignan intereses mediante un formulario.

| Materia | Periodo | Estado |
|:---:|:---:|:---:|
| Lenguajes de Programación | 2026-2 | Completado |

| Funcionalidad | Descripción |
|---|---|
| **Acceso** | Crear una cuenta, iniciar sesión y cerrar sesión. |
| **Panel principal** | Consultar los totales de personas, intereses y usuarios. |
| **Intereses** | Crear intereses con un nombre y una descripción. |
| **Personas** | Registrar nombre y correo, y seleccionar los intereses asociados. |
| **Usuarios** | Consultar las cuentas registradas y su fecha de registro. |

## Galería

<div align="center">

### Panel principal

El panel reúne los totales de personas, intereses y usuarios después de iniciar sesión.

<a href="screenshots/panel-principal.png">
  <img src="screenshots/panel-principal.png" alt="Panel de EjemploSeg con los totales de personas, intereses y usuarios" width="850">
</a>

*Pulsa sobre una captura para verla en tamaño completo.*

</div>

### 🔐 Acceso a la aplicación

<table>
  <tr>
    <th width="50%" align="center">Crear cuenta</th>
    <th width="50%" align="center">Iniciar sesión</th>
  </tr>
  <tr>
    <td align="center">
      <a href="screenshots/crear-cuenta.png">
        <img src="screenshots/crear-cuenta.png" alt="Formulario de registro de una cuenta" width="420">
      </a>
      <br><br>
      <sub>Registro con nombre, correo y confirmación de contraseña.</sub>
    </td>
    <td align="center">
      <a href="screenshots/iniciar-sesion.png">
        <img src="screenshots/iniciar-sesion.png" alt="Formulario de inicio de sesión" width="420">
      </a>
      <br><br>
      <sub>Ingreso al panel con una cuenta registrada.</sub>
    </td>
  </tr>
</table>

### 📝 Registro de personas e intereses

<table>
  <tr>
    <th width="50%" align="center">Crear un interés</th>
    <th width="50%" align="center">Asignar intereses</th>
  </tr>
  <tr>
    <td align="center">
      <a href="screenshots/crear-interes.png">
        <img src="screenshots/crear-interes.png" alt="Formulario y confirmación de creación de un interés" width="420">
      </a>
      <br><br>
      <sub>El sistema confirma que el interés quedó guardado.</sub>
    </td>
    <td align="center">
      <a href="screenshots/asignar-intereses.png">
        <img src="screenshots/asignar-intereses.png" alt="Formulario de persona con una opción de interés seleccionada" width="420">
      </a>
      <br><br>
      <sub>Al registrar una persona se pueden seleccionar varios intereses.</sub>
    </td>
  </tr>
</table>

### 📋 Confirmación y listado

<table>
  <tr>
    <th width="50%" align="center">Persona registrada</th>
    <th width="50%" align="center">Listado de usuarios</th>
  </tr>
  <tr>
    <td align="center">
      <a href="screenshots/persona-creada.png">
        <img src="screenshots/persona-creada.png" alt="Mensaje de confirmación después de registrar una persona" width="420">
      </a>
      <br><br>
      <sub>Confirmación de que la persona se guardó correctamente.</sub>
    </td>
    <td align="center">
      <a href="screenshots/listado-usuarios.png">
        <img src="screenshots/listado-usuarios.png" alt="Tabla de usuarios con nombre, correo y fecha de registro" width="420">
      </a>
      <br><br>
      <sub>Consulta de las cuentas de acceso registradas.</sub>
    </td>
  </tr>
</table>

---

## Tecnologías

| Tecnología | Uso |
|---|---|
| **PHP y Laravel** | Rutas, controladores y lógica de la aplicación. |
| **Laravel Fortify** | Registro y autenticación de usuarios. |
| **Eloquent** | Persistencia y relación entre personas e intereses. |
| **Blade** | Plantillas del panel y los formularios. |
| **Tailwind CSS y Vite** | Estilos y compilación de recursos. |
| **Composer y npm** | Instalación de dependencias. |

## Instalación

Necesitas PHP, Composer, Node.js y npm compatibles con las dependencias declaradas en `composer.json` y `package.json`.

1. Clona el repositorio e instala las dependencias. En Windows puedes ejecutar estos comandos desde CMD:

   ```cmd
   git clone https://github.com/AlejandraIturralde/laravel.git
   cd laravel
   composer install
   npm ci
   copy .env.example .env
   php artisan key:generate
   ```

2. Abre `.env` y configura la conexión a tu base de datos con las variables `DB_` del proyecto. Si utilizas SQLite, crea el archivo de base de datos que indique la configuración.
3. Aplica las migraciones, compila los recursos e inicia el servidor:

   ```cmd
   php artisan migrate
   npm run build
   php artisan serve
   ```

4. Abre la dirección que muestra la terminal, normalmente `http://127.0.0.1:8000`.

## Uso

1. Crea una cuenta e inicia sesión.
2. En **Crear interés**, escribe el nombre y una descripción opcional y guarda el registro.
3. En **Crear persona**, ingresa el nombre y el correo. Selecciona los intereses que correspondan y pulsa **Guardar persona**.
4. Abre **Gestión de Usuarios** para consultar las cuentas registradas.

## Organización del proyecto

| Ruta | Contenido |
|---|---|
| `routes/web.php` | Rutas del panel, formularios y listado de usuarios. |
| `app/Http/Controllers/` | Procesamiento de formularios y controladores de las vistas. |
| `app/Models/` | Modelos y relaciones de la aplicación. |
| `database/migrations/` | Definiciones de la estructura de la base de datos. |
| `resources/views/` | Plantillas Blade. |
| `screenshots/` | Capturas de la galería. |

## Métricas de progreso

| Indicador | Valor |
|---|---|
| Commits totales | 5 |
| Issues cerrados / PRs fusionados | 0/0 |
| Cobertura de pruebas | 0/0 |
| Última actualización | 2026-10-01 |

## Aprendizajes

- **Habilidades desarrolladas.** Aprendí a conectar formularios Blade con controladores y modelos de Laravel, y a combinar el registro de datos con la autenticación.
- **Qué funcionó bien.** Registrar los intereses por separado permitió reutilizarlos y seleccionar varios al crear una persona.
- **Qué se podría mejorar.** Agregaría pruebas para el acceso y la validación de formularios, además de opciones para editar los registros.
- **Conceptos aplicados.** Arquitectura MVC, rutas protegidas, validación, migraciones y relaciones de muchos a muchos.

## Equipo de trabajo

- [Alejandra Iturralde](https://github.com/AlejandraIturralde)

---

<div align="center">

**EjemploSeg · Portafolio académico**

[Ver portafolio](https://alejandraiturralde.github.io/)

</div>
