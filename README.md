# Laboratorio: Instalación y configuración de Laravel para la implementación de Login

|  | |
|:---|:---|
| Estudiante | Isnayana Hernandez |
| Cédula | 8-1044-359 |
| Grupo | 1S3122 |
| Docente | Irina Fong |
| Fecha | 23-10-2026 |

---

## 1. Introducción y objetivos

En este laboratorio se realizó la preparación del entorno de desarrollo necesario para trabajar con Laravel, comenzando por la instalación y configuración de las herramientas fundamentales para ejecutar proyectos web con PHP. Se trabajó con Composer como administrador de dependencias, Laravel como framework de desarrollo y Node.js junto con npm para gestionar los recursos del frontend.

Posteriormente, se creó y configuró el proyecto, estableciendo la conexión con una base de datos MySQL y preparando los componentes necesarios para desarrollar un sistema de autenticación. Como aplicación de los conocimientos adquiridos, se implementaron las funcionalidades de registro e inicio de sesión, verificando que los usuarios pudieran registrarse y acceder correctamente al sistema.

**Objetivos:**
- Instalar y verificar Composer como administrador de dependencias de PHP.
- Instalar Laravel y conocer los comandos básicos para crear y administrar proyectos.
- Instalar Node.js y npm para gestionar las dependencias del frontend.
- Configurar el entorno de desarrollo y la conexión con MySQL.
- Comprender el proceso de preparación de un proyecto Laravel antes de implementar funcionalidades.
- Aplicar la configuración realizada mediante un sistema de Login y Registro.

## 2. Tecnologías y herramientas utilizadas

- **PHP:** Lenguaje necesario para ejecutar Laravel y desarrollar la lógica del proyecto.
- **Composer:** Administrador de dependencias utilizado para instalar y gestionar los paquetes de PHP.
- **Laravel 13:** Framework utilizado para desarrollar la aplicación web.
- **Node.js:** Entorno de ejecución utilizado para trabajar con herramientas del frontend.
- **npm:** Administrador de paquetes utilizado para instalar las dependencias de JavaScript.
- **MySQL:** Sistema de gestión de bases de datos utilizado para almacenar la información de los usuarios.
- **Laravel UI:** Paquete utilizado para generar la estructura de autenticación.
- **Bootstrap 5:** Framework CSS utilizado para los componentes visuales de la aplicación.
- **Vite:** Herramienta utilizada para compilar y administrar los recursos del frontend.
- **Visual Studio Code:** Editor de código utilizado para trabajar con los archivos del proyecto.

## 3. Instalación y configuración del entorno de desarrollo

### 3.1. Verificación de PHP

Antes de instalar Laravel, se verificó que PHP estuviera disponible en el equipo, ya que es el lenguaje sobre el cual funciona este framework.

Para comprobar la instalación se utilizó el siguiente comando:

```bash
php -v
```
<img width="332" height="74" alt="image" src="https://github.com/user-attachments/assets/4da333c1-e181-42e0-b970-8d963b1526df" />

Este comando permite visualizar la versión de PHP instalada y comprobar que se encuentra disponible desde la terminal.

### 3.2. Instalación de Composer

Composer es una herramienta fundamental para trabajar con proyectos PHP, debido a que permite administrar las bibliotecas y dependencias que necesita una aplicación.

Una vez instalado, se verificó su funcionamiento mediante:

```bash
composer -V
```
<img width="866" height="385" alt="Captura de pantalla 2026-10-07 084305" src="https://github.com/user-attachments/assets/60bb3505-2ec0-43ad-9389-3db8d06b46f9" />

Este comando muestra la versión de Composer instalada y permite confirmar que puede ejecutarse desde la terminal.

### 3.3. Instalación de Laravel

Después de preparar PHP y Composer, se procedió a instalar Laravel. Este framework proporciona una estructura organizada para desarrollar aplicaciones web, facilitando el manejo de rutas, controladores, modelos, vistas y bases de datos.

Para crear un nuevo proyecto se puede utilizar:

```bash
composer create-project laravel/laravel mi-proyecto-laravel
```

Una vez finalizada la instalación, se accede a la carpeta del proyecto:

```bash
cd mi-proyecto-laravel
```

Para comprobar que Laravel está instalado correctamente se ejecuta:

```bash
php artisan --version
```
<img width="303" height="34" alt="image" src="https://github.com/user-attachments/assets/a6d170fc-5d25-41d9-ae03-9cf0154a6be3" />


Artisan es la herramienta de línea de comandos de Laravel y permite ejecutar diferentes operaciones relacionadas con la administración del proyecto.

### 3.4. Instalación de Node.js y npm

Node.js permite ejecutar herramientas de JavaScript necesarias para preparar los recursos del frontend. Por su parte, npm administra los paquetes que utiliza el proyecto.

Para comprobar que ambas herramientas se encuentran instaladas se ejecutan los siguientes comandos:

```bash
node -v
npm -v
```
<img width="236" height="34" alt="image" src="https://github.com/user-attachments/assets/c3322051-5a70-4d0a-936d-cd8755f60ede" />

<img width="231" height="29" alt="image" src="https://github.com/user-attachments/assets/14cfeb8f-1aa6-404c-9691-87012d279392" />

Con esto se verifican las versiones disponibles de Node.js y npm.

### 3.5. Instalación de dependencias del proyecto

Con el entorno preparado, se instalaron las dependencias necesarias para el funcionamiento de la aplicación.

En los proyectos Laravel, Composer administra las dependencias de PHP mediante el archivo `composer.json`, mientras que npm administra las dependencias del frontend mediante `package.json`.

Para instalar las dependencias de JavaScript se utiliza:

```bash
npm install
```
<img width="266" height="97" alt="image" src="https://github.com/user-attachments/assets/66ca6cd0-bcbf-449c-82c0-6e0c73989495" />

Este comando descarga los paquetes definidos en `package.json`, necesarios para trabajar con herramientas como Bootstrap, Sass y Vite.

## 4. Creación y configuración del proyecto Laravel

### 4.1. Estructura del proyecto

Una vez creado el proyecto, se identificaron las principales carpetas y archivos que conforman la estructura de Laravel.

<img width="215" height="441" alt="image" src="https://github.com/user-attachments/assets/e65e96e7-6503-43a2-a0af-592e3a850440" />


Entre los elementos más importantes se encuentran:

- `app/`: contiene la lógica principal de la aplicación, incluyendo controladores, modelos y proveedores.
- `bootstrap/`: contiene los archivos utilizados para iniciar el framework.
- `config/`: almacena los archivos de configuración.
- `database/`: contiene las migraciones y otros elementos relacionados con la base de datos.
- `public/`: funciona como punto de entrada público de la aplicación.
- `resources/`: contiene las vistas y los recursos del frontend.
- `routes/`: almacena las rutas de la aplicación.
- `storage/`: guarda archivos generados por la aplicación, registros y otros datos.
- `tests/`: contiene los archivos destinados a las pruebas.

### 4.2. Configuración del archivo .env

El archivo `.env` permite definir variables de entorno utilizadas por Laravel, como el nombre de la aplicación, el entorno de ejecución y los parámetros de conexión con la base de datos.

Para este proyecto se configuró la conexión con MySQL:

<img width="112" height="79" alt="image" src="https://github.com/user-attachments/assets/dfe2998e-1da3-4592-8579-b04cf8b502d1" />


Estos valores permiten establecer la conexión entre Laravel y la base de datos creada para el laboratorio.

### 4.3. Generación de la clave de aplicación

Laravel utiliza una clave de aplicación para diferentes mecanismos internos de seguridad. Para generar esta clave se utiliza:

```bash
php artisan key:generate
```

El comando establece el valor de `APP_KEY` dentro del archivo `.env`.

### 4.4. Configuración de la base de datos

Después de establecer los parámetros de conexión, se creó la base de datos `bdlaravel` en MySQL.

Laravel utiliza las migraciones para crear y modificar las tablas de la base de datos mediante archivos que describen su estructura.

Para ejecutar las migraciones se utiliza:

```bash
php artisan migrate
```
<img width="587" height="87" alt="Captura de pantalla 2026-10-16 115941" src="https://github.com/user-attachments/assets/a2890b9f-d6ac-4c07-afec-a1f74b21da65" />

Este proceso permite crear las tablas necesarias para el funcionamiento de la aplicación, incluyendo la tabla `users`, donde se almacenan los datos de los usuarios registrados.

<img width="890" height="415" alt="image" src="https://github.com/user-attachments/assets/62bd37f2-c6ce-408d-85b2-4908e8aa3673" />


## 5. Preparación de los recursos del frontend

Laravel utiliza herramientas adicionales para gestionar los estilos y scripts de la interfaz web.

En este proyecto se trabaja con Bootstrap, Sass y Vite, cuyas dependencias se encuentran definidas en `package.json`.

Después de instalar los paquetes mediante npm, se pueden compilar los recursos para producción con:

```bash
npm run build
```

Durante el desarrollo también se puede utilizar:

```bash
npm run dev
```
<img width="265" height="153" alt="image" src="https://github.com/user-attachments/assets/74f6d109-55af-4e8a-a308-842a060b94a2" />


Vite permite procesar los archivos del frontend y facilitar los cambios durante el desarrollo de la aplicación.

## 6. Implementación de Login y Registro

<img width="688" height="353" alt="Captura de pantalla 2026-11-05 204713" src="https://github.com/user-attachments/assets/f753cf31-cdc2-4ac8-ab31-94b0ebf4c798" />

<img width="732" height="361" alt="Captura de pantalla 2026-11-05 215130" src="https://github.com/user-attachments/assets/5d3ca24e-d654-4225-a8b4-d612d3b8e630" />


Una vez preparado el entorno y configurada la aplicación, se trabajó en la implementación del sistema de autenticación.

### 6.1. Laravel UI

Se utilizó Laravel UI para incorporar la estructura necesaria para el sistema de autenticación. Este paquete permite generar las vistas y controladores relacionados con el inicio de sesión y el registro de usuarios.

### 6.2. Rutas de autenticación

En el archivo `routes/web.php` se encuentra la instrucción:

```php
Auth::routes();
```

Esta instrucción registra las rutas utilizadas por las funcionalidades de autenticación.

También se configuró la ruta `/home`, que permite acceder al panel principal después de iniciar sesión.

### 6.3. Formularios de Login y Registro

Se trabajó con las vistas `login.blade.php` y `register.blade.php`, ubicadas dentro de `resources/views/auth/`.

- **Login:** permite ingresar el correo electrónico y la contraseña para acceder a una cuenta existente.
- **Registro:** permite crear una nueva cuenta mediante los campos de nombre, correo electrónico, contraseña y confirmación de contraseña.

Los formularios utilizan el método POST y la directiva `@csrf` para incorporar protección contra solicitudes falsificadas.

### 6.4. Validación y almacenamiento de usuarios

El controlador `RegisterController.php` establece las validaciones de los datos ingresados. Entre ellas se comprueba que el nombre y el correo sean obligatorios, que el correo no esté registrado previamente y que la contraseña tenga al menos ocho caracteres y coincida con su confirmación.

Después de validar la información, el sistema crea el usuario y almacena sus datos en la tabla `users` de MySQL.

La contraseña se procesa mediante `Hash::make()` para evitar que se guarde como texto plano.

### 6.5. Acceso al panel principal

El controlador `LoginController.php` gestiona el proceso de inicio de sesión y redirige al usuario autenticado hacia `/home`.

El acceso al panel principal está protegido mediante el middleware `auth`, que impide que los usuarios sin una sesión iniciada puedan visualizar esa página.

## 7. Ejecución y pruebas del proyecto

Para ejecutar la aplicación durante el desarrollo se utiliza:

```bash
php artisan serve
```

Este comando inicia el servidor de desarrollo de Laravel. La aplicación puede visualizarse desde el navegador utilizando la dirección local que muestra la terminal.

Posteriormente, se realizaron las siguientes comprobaciones:

1. Se accedió al formulario de registro.
2. Se ingresaron los datos de un nuevo usuario.
3. Se verificó que el registro apareciera correctamente en la tabla `users` de MySQL.
4. Se comprobó que la contraseña estuviera almacenada mediante hash.
5. Se inició sesión utilizando las credenciales del usuario creado.
6. Se verificó la redirección hacia el panel principal.
7. Se comprobó el funcionamiento de la navegación y la opción de cerrar sesión.

**Resultado:** El sistema permitió registrar nuevos usuarios, almacenar sus datos en MySQL e iniciar sesión correctamente, confirmando que la configuración previa y las funcionalidades de autenticación estaban operativas.

<img width="940" height="479" alt="Captura de pantalla 2026-11-05 210325" src="https://github.com/user-attachments/assets/e3c239ce-b643-4f84-8fc6-549477731dca" />

<img width="678" height="164" alt="Captura de pantalla 2026-11-05 204757" src="https://github.com/user-attachments/assets/f0e5b660-d953-4965-8bfe-b5220a01498d" />


## 8. Conclusiones

La realización de este laboratorio permitió comprender la importancia de preparar correctamente un entorno de desarrollo antes de comenzar a trabajar con un framework. La instalación de PHP, Composer, Laravel y Node.js permitió identificar la función que cumple cada herramienta dentro del desarrollo de aplicaciones web y cómo se complementan para mantener organizado un proyecto.

También se comprendió el proceso de creación y configuración de un proyecto Laravel, desde la administración de dependencias hasta la conexión con MySQL y la preparación de los recursos del frontend mediante npm y Vite. Esta configuración fue necesaria para poder trabajar posteriormente con las funcionalidades de autenticación.

Finalmente, la implementación de Login y Registro permitió poner en práctica los conocimientos adquiridos. La comprobación del almacenamiento de usuarios en la base de datos y el acceso al panel principal confirmó el funcionamiento de la aplicación y reforzó la comprensión del proceso de desarrollo con Laravel.

## 9. Referencias

- Composer. (s. f.). *Composer Documentation*. https://getcomposer.org/doc/
- Laravel. (s. f.). *Laravel Documentation*. https://laravel.com/docs
- Laravel. (s. f.). *Laravel UI*. GitHub. https://github.com/laravel/ui
- Node.js. (s. f.). *Node.js Documentation*. https://nodejs.org/docs/
- npm. (s. f.). *npm Documentation*. https://docs.npmjs.com/
- Bootstrap. (s. f.). *Bootstrap Documentation*. https://getbootstrap.com/docs/5.3/getting-started/introduction/
- MySQL. (s. f.). *MySQL Documentation*. https://dev.mysql.com/doc/
<p align="center"><a href="https://laravel.com" target="_blank"><img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" width="400" alt="Laravel Logo"></a></p>

<p align="center">
<a href="https://github.com/laravel/framework/actions"><img src="https://github.com/laravel/framework/workflows/tests/badge.svg" alt="Build Status"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/dt/laravel/framework" alt="Total Downloads"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/v/laravel/framework" alt="Latest Stable Version"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/l/laravel/framework" alt="License"></a>
</p>

## About Laravel

Laravel is a web application framework with expressive, elegant syntax. We believe development must be an enjoyable and creative experience to be truly fulfilling. Laravel takes the pain out of development by easing common tasks used in many web projects, such as:

- [Simple, fast routing engine](https://laravel.com/docs/routing).
- [Powerful dependency injection container](https://laravel.com/docs/container).
- Multiple back-ends for [session](https://laravel.com/docs/session) and [cache](https://laravel.com/docs/cache) storage.
- Expressive, intuitive [database ORM](https://laravel.com/docs/eloquent).
- Database agnostic [schema migrations](https://laravel.com/docs/migrations).
- [Robust background job processing](https://laravel.com/docs/queues).
- [Real-time event broadcasting](https://laravel.com/docs/broadcasting).

Laravel is accessible, powerful, and provides tools required for large, robust applications.

## Learning Laravel

Laravel has the most extensive and thorough [documentation](https://laravel.com/docs) and video tutorial library of all modern web application frameworks, making it a breeze to get started with the framework.

In addition, [Laracasts](https://laracasts.com) contains thousands of video tutorials on a range of topics including Laravel, modern PHP, unit testing, and JavaScript. Boost your skills by digging into our comprehensive video library.

You can also watch bite-sized lessons with real-world projects on [Laravel Learn](https://laravel.com/learn), where you will be guided through building a Laravel application from scratch while learning PHP fundamentals.

## Agentic Development

Laravel's predictable structure and conventions make it ideal for AI coding agents like Claude Code, Cursor, and GitHub Copilot. Install [Laravel Boost](https://laravel.com/docs/ai) to supercharge your AI workflow:

```bash
composer require laravel/boost --dev

php artisan boost:install
```

Boost provides your agent 15+ tools and skills that help agents build Laravel applications while following best practices.

## Contributing

Thank you for considering contributing to the Laravel framework! The contribution guide can be found in the [Laravel documentation](https://laravel.com/docs/contributions).

## Code of Conduct

In order to ensure that the Laravel community is welcoming to all, please review and abide by the [Code of Conduct](https://laravel.com/docs/contributions#code-of-conduct).

## Security Vulnerabilities

If you discover a security vulnerability within Laravel, please send an e-mail to Taylor Otwell via [taylor@laravel.com](mailto:taylor@laravel.com). All security vulnerabilities will be promptly addressed.

## License

The Laravel framework is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).
