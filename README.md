# SIGI-LTS — Sistema de Gestión Institucional

> Sistema creado originalmente por **Aníbal Yucra** (`anibalyucra20/SIGI`). Este repositorio (`UNKNOWN432HZ/SIGI-LTS`) preserva su legado técnico manteniendo la continuidad del sistema MVC en PHP y se encuentra en desarrollo y mantenimiento por parte de los colaboradores.

Plataforma web con arquitectura MVC en PHP orientada a la gestión académica y administrativa.

## Requisitos

- PHP 8.2+
- MySQL 8.0+
- Composer
- Apache con `mod_rewrite` habilitado

## Instalación local

1. Ejecuta `composer install`
2. Copia `config/config example.php` como `config/config.php` y ajusta tus credenciales de base de datos y `BASE_URL`
3. Importa el esquema y datos iniciales en tu servidor MySQL/MariaDB
4. Coloca el proyecto en el directorio del servidor web y accede mediante `http://localhost/SIGI-LTS`

## Estructura del repositorio

```text
SIGI-LTS/
├── app/
│   ├── controllers/         # Controladores por módulo
│   ├── helpers/             # Integraciones y utilidades
│   ├── models/              # Modelos PDO por módulo
│   ├── utils/               # PDF (MYPDF) y correo (Mailer)
│   └── views/               # Vistas PHP por módulo y layouts
├── config/
│   ├── config example.php   # Plantilla de configuración
│   ├── moodle_modules.php   # Mapeo de módulos Moodle
│   └── routes.php           # Definiciones de rutas
├── core/
│   ├── App.php              # Enrutador y despachador MVC
│   ├── Auth.php             # Sesión, roles y permisos por sistema
│   ├── Controller.php       # Controlador base y middleware de sesión
│   ├── Model.php            # Conexión PDO singleton y auditoría
│   └── Router.php           # Utilidad de enrutamiento
├── docs/                    # Documentación
├── public/
│   ├── assets/              # CSS, JS, fuentes y SCSS del tema
│   ├── img/                 # Imágenes del tema
│   ├── .htaccess            # Reescritura de URLs hacia index.php
│   └── index.php            # Punto de entrada público
├── .htaccess                # Redirección raíz hacia public/
├── composer.json            # Dependencias
└── README.md
```
