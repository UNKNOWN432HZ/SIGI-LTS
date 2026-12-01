# Documento de Resguardo, Contexto y Delegación Técnica: Proyecto SIGI

## 1. Propósito e Historia del Proyecto

- **Sistema:** SIGI (Sistema de Gestión Institucional) — Plataforma web orientada a la gestión académica y administrativa de instituciones de educación superior/técnica (estudiantes, asistencia, calificaciones, evaluaciones, EFSRT, encuestas, dashboards por roles).
- **Autor Original:** Aníbal Yucra (`anibalyucra20/SIGI`).
- **Contexto de Continuidad:** Tras el fallecimiento de su creador original, se estableció una estrategia de preservación y evolución en dos frentes bajo la cuenta `UNKNOWN432HZ` para honrar su legado técnico, garantizar la continuidad operativa de las instituciones que dependen del sistema actual y construir una arquitectura moderna a futuro.

---

## 2. Auditoría del Historial

Durante la revisión del historial del repositorio original (`anibalyucra20/SIGI`), se detectó que en noviembre de 2026 se fusionaron aportes de terceros correspondientes a módulos de inventario, bolsa laboral y tutoría.

### Punto de Restauración Oficial (Línea Base Limpia)

- **Commit Hash Base:** `771625b`
- **Fecha:** `2026-10-21`
- **Autor:** `anibal yucra`
- **Mensaje:** `Update Estudiantes.php`
- **Estado:** 100% íntegro. Contiene todo el código puro estable y funcional desarrollado por el autor original antes de los merges externos.
- **Respaldo de Seguridad:** En ambos repositorios locales existe una rama local llamada `respaldo-original` que conserva los commits posteriores (incluidos los 3 últimos ajustes móviles de Aníbal del `2026-11-10`: `b4cf21a`, `8d6db57`, `557be9d`) en caso de requerir consulta puntual mediante `git cherry-pick` o `git show`.

---

## 3. Arquitectura de Repositorios y Estrategia Dual

| Atributo | Repositorio 1: `SIGI-LTS` | Repositorio 2: `SIGI-NXT` |
| :--- | :--- | :--- |
| **URL en GitHub** | https://github.com/UNKNOWN432HZ/SIGI-LTS | https://github.com/UNKNOWN432HZ/SIGI-NXT |
| **Enfoque** | Estabilidad, Resiliencia y Seguridad (PHP) | Reescritura Moderna desde Cero (TypeScript) |
| **Estado Actual** | Código PHP MVC original restaurado en la raíz al commit `771625b` (269 commits). | Código PHP original aislado para referencia funcional. |
| **Objetivo Técnico** | Mantener en producción el sistema actual sin interrupciones, endureciendo su seguridad y compatibilidad. | Reconstruir el sistema bajo arquitectura moderna, tipado estricto y escalabilidad, usando `/legacy-php` como especificación funcional. |

---

## 4. Guía de Delegación y Hoja de Ruta por Repositorio

### A. Delegación para `SIGI-LTS` (Mantenimiento y Modernización PHP)

**Misión:** Convertir el código MVC original (escrito originalmente para PHP 7.4+) en una versión resiliente, segura y compatible con PHP 8.2/8.3+, sin alterar las reglas de negocio.

- **Estructura del Código:**
  - `app/` — Controladores (`Academico/`, etc.), Modelos y Vistas.
  - `config/` — Configuración de conexión a base de datos y constantes del sistema.
  - `core/` — Motor MVC propio (enrutador, controlador base, autocarga).
  - `public/` — Punto de entrada (`index.php`), assets, CSS, JS.

- **Tareas Prioritarias para el Equipo / Desarrollador:**
  1. **Auditoría de Seguridad Inmediata:** Revisar todas las consultas en `app/models` y `core/` para asegurar el uso estricto de Sentencias Preparadas (PDO) y prevenir Inyección SQL; implementar protección CSRF en formularios y sanitización de salidas (XSS).
  2. **Compatibilidad PHP 8.x:** Corregir advertencias de depreciación (*deprecations*), tipado estricto de parámetros/retornos y manejo de errores/excepciones (`try/catch` global con logs estructurados).
  3. **Gestión de Entorno:** Migrar credenciales sensibles de `config/config.php` a variables de entorno (`.env` mediante `vlucas/phpdotenv` en Composer).
  4. **Despliegue Resiliente:** Configurar `Dockerfile` y `docker-compose.yml` (Apache/Nginx + PHP 8.3 + MySQL/MariaDB) para estandarizar despliegues institucionales.

### B. Delegación para `SIGI-NXT` (Reescritura en TypeScript — Patrón Strangler Fig)

**Misión:** Desarrollar la nueva generación de SIGI en TypeScript, migrando módulo por módulo y eliminando progresivamente la carpeta `/legacy-php` a medida que cada funcionalidad quede validada.

- **Metodología de Trabajo:**
  1. **Fuente de Verdad Funcional:** Antes de programar un módulo en TypeScript, inspeccionar su equivalente dentro de `/legacy-php/app/` para extraer reglas de negocio, validaciones, roles de usuario y estructura de tablas SQL.
  2. **Aislamiento Técnico:** Configurar `tsconfig.json`, ESLint y Prettier para excluir explícitamente la carpeta `legacy-php/` del análisis estático y compilación.
  3. **Migración Incremental (Borrado Progresivo):**
     - **Fase 1:** Diseño de esquema de base de datos (ORM moderno como Prisma o Drizzle manteniendo compatibilidad o script de migración desde la BD legacy) + Autenticación y Roles.
     - **Fase 2:** Núcleo Académico (Estudiantes, Docentes, Unidades Didácticas, Matrículas).
     - **Fase 3:** Operación Diaria (Asistencia, Calificaciones, Evaluaciones, EFSRT).
     - **Fase 4:** Reportes, Encuestas y Dashboards analíticos.
  4. **Criterio de Aceptación por Módulo:** Cada vez que un módulo en TypeScript pase pruebas funcionales contra los casos de uso de `legacy-php`, se eliminan sus archivos correspondientes en `/legacy-php` dentro del mismo Pull Request o commit.

---

## 5. Reglas

1. **Flujo de Git:** Prohibido hacer commits directos a `main` sin revisión; usar ramas descriptivas (`fix/...`, `feat/...`, `refactor/...`) y Pull Requests.
2. **Preservación de Lógica:** Ningún cambio en `SIGI-LTS` o `SIGI-NXT` debe alterar cálculos académicos sin haber validado previamente el comportamiento.
