# Games-hub
* Grupo 2
* Curso escolar: 2025/2026
* Asignatura: Evolución y gestión de la configuración

## Miembros del equipo: escala de 1 al 10 con el esfuerzo hecho en el proyecto (10 mayor implicación, 1 menor implicación)

| Miembro | Implicación |
|-----------|-----------|
| Bermudo Álvarez, Rafael | 10 |
| Manrique Riquelme, Javier | 10 |
| Paleteiro López, Alberto José | 10 |
| Ramírez Martínez, Jesús | 10 |
| Sánchez Castro, Isabel | 10 |
| Vicente Valderrama, David | 10 |

## Enlaces de interés:
* [Repositorio de código](https://github.com/EGC-games-hub/games-hub)
* [Sistema desplegado en preproducción](https://pre-production-e7sq.onrender.com/)
* [Sistema desplegado en producción](https://games-hub-vx1c.onrender.com)

## Enlace a la documentación
* [Enlace a la documentación principal](https://github.com/EGC-games-hub/games-hub/blob/main/README.md)

## Indicadores del proyecto
| Miembro del equipo |	Horas |	Commits | LoC |	Test |	Issues |	Work Item |	Dificultad |
|-----------|-----------|-----------|-----------|-----------|-----------|-----------|-----------|
| Bermudo Álvarez, Rafael | 14 | 9 |	1372 |	6|	10 |	newdatasets, 2fa, trending datasets, comments on datasets |	Mandatory(1),H(1),M(1),L(1) |
| Manrique Riquelme, Javier | 14 |	8 |	1027 |	11 |	9 |	newdatasets, 2fa, trending datasets, comments on datasets |Mandatory(1),H(1),M(1),L(1) |
| Paleteiro López, Alberto José | 14 |	12 |	3261 |	5 |	10 |	newdatasets, 2fa, trending datasets, comments on dataset | Mandatory(1),H(1),M(1),L(1) |
| Ramírez Martínez, Jesús | 15	| 13 |	214 |	5 | 11	| fakenodo, automatic dataset recommendations, admin roles, view user profile | Mandatory(1)/H(1)/M(1)/L(1) |
| Sánchez Castro, Isabel | 18 |	35 |	14.101 |11 |	11 | fakenodo, automatic dataset recommendations, admin roles, view user profile  |	Mandatory(1)/H(1)/M(1)/L(1) |
| Vicente Valderrama, David | 15 | 68 | 2684 | 5 | 8 | fakenodo, automatic dataset recommendations, admin roles, view user profile | Mandatory(1)/H(1)/M(1)/L(1) |

## Integración con otros equipos
No ha habido integración con ningún equipo.

## Resumen ejecutivo
El proyecto presentado consiste en la ampliación y mejora funcional de la aplicación web uvlhub, una plataforma inicialmente diseñada para la gestión y publicación de datasets de tipo uvl. La aplicación base ofrecía funcionalidades básicas de carga y descarga de datasets, navegación por categorías y un sistema simple de gestión de usuarios.

El principal objetivo del proyecto ha sido implementar nuevas funcionalidades que permitan tanto a usuarios como a administradores interactuar con la plataforma de manera más eficiente, segura y completa, manteniendo la coherencia con la arquitectura existente y garantizando la compatibilidad con el código base.

Una de las ampliaciones más destacadas ha sido la incorporación de Fakenodo, una funcionalidad que sustituye la dependencia de Zenodo para la publicación de datasets. Esta adaptación ha permitido que los usuarios puedan subir y gestionar sus datasets directamente en la plataforma sin requerir la utilización de servicios externos, lo que permite evitar restricciones por limitación de uso de la API de Zenodo. Esta mejora ha requerido un análisis detallado del código existente y la creación de nuevas rutas y controladores que permitan manejar la carga, almacenamiento y recuperación de archivos de manera eficiente y segura.

Asimismo, se ha añadido la posibilidad de cambiar el tipo de dataset a CSV, ofreciendo mayor flexibilidad en el formato de los datos que los usuarios pueden publicar. Esta funcionalidad implica que la aplicación pueda procesar diferentes tipos de archivos y adaptarse a las necesidades concretas de los usuarios, favoreciendo la interoperabilidad y la accesibilidad de la información. Junto con esto, se ha implementado un sistema de recomendaciones automáticas de datasets, que analiza el comportamiento y preferencias de los usuarios para sugerir contenidos relevantes, aumentando la interacción y mejorando la experiencia general en la plataforma.

La seguridad de la aplicación ha sido otro aspecto prioritario en el trabajo realizado. Se ha incorporado un sistema de autenticación de dos factores (2FA) que refuerza la protección de las cuentas de usuario, reduciendo significativamente el riesgo de accesos no autorizados. Además, se ha desarrollado la funcionalidad de visualización de perfiles de usuario, permitiendo que cada miembro pueda consultar información pública de otros usuarios que han subido datasets a la aplicación.

En términos de gestión de la comunidad y contenido, se han introducido varias mejoras relevantes: la posibilidad de ver los datasets más populares de la aplicación, añadir comentarios en los datasets y la implementación de roles de administrador que facilitan la supervisión y moderación de la plataforma. Estas funcionalidades contribuyen a fomentar la participación activa de los usuarios, mejoran la organización de la información y permiten a los administradores mantener la calidad y coherencia de los contenidos publicados.

Se han realizado pruebas unitarias y de integración para garantizar que las mejoras funcionen correctamente y no introduzcan errores en las funcionalidades ya existentes, asegurando así la estabilidad y confiabilidad de la aplicación.

Como resultado del trabajo realizado, la plataforma Games Hub cuenta ahora con un conjunto de funcionalidades significativamente ampliado y mejorado, que ofrece a los usuarios una experiencia más completa y segura, y proporciona a los administradores herramientas más eficaces para la gestión y supervisión de contenidos y usuarios. La integración de Fakenodo, la adaptación a formatos CSV, el sistema de recomendaciones automáticas, la implementación de 2FA, la gestión de perfiles y roles, y las funcionalidades de trending y comentarios constituyen un avance sustancial respecto al estado inicial de la aplicación, elevando tanto su valor funcional como su potencial de adopción dentro de la comunidad.

En conclusión, el proyecto ha permitido aplicar conceptos fundamentales de mantenimiento evolutivo de software, integración de nuevas funcionalidades y mejora de la experiencia de usuario en aplicaciones web. Ha supuesto un desafío de análisis, diseño e implementación, enfrentando cuestiones de compatibilidad con el sistema base, seguridad, gestión de datos y usabilidad. Las mejoras introducidas no solo cumplen con los objetivos planteados al inicio del proyecto, sino que también aportan valor adicional al ecosistema de la aplicación, posicionándola como una plataforma más completa, flexible y segura para la gestión de datasets y la interacción de la comunidad.

## Descripción del sistema
### Descripción del Sistema: Games Hub 

#### 1. Introducción

Games Hub es una plataforma web diseñada para la gestión, exploración y análisis de modelos de características (feature models) en formato Games. El sistema integra principios de Ciencia Abierta mediante su conexión con Fakenodo y proporciona herramientas avanzadas de análisis a través de Flamapy, representando una solución completa para investigadores en líneas de productos software y modelos de variabilidad.

#### 2. Arquitectura del Sistema

###### 2.1 Vista General

Games Hub implementa una arquitectura modular basada en el patrón MVC adaptado a Flask, estructurada en tres capas: **Presentación** (Flask + Jinja2 + Bootstrap 5.3.2), **Lógica de Negocio** (servicios y repositorios), y **Persistencia** (SQLAlchemy 3.1.1 con MariaDB). Las migraciones se gestionan mediante Alembic 1.16.4.

###### 2.2 Arquitectura Modular

El sistema está organizado en 13 módulos funcionales independientes en `app/modules/`: auth (autenticación), dataset (gestión de conjuntos de datos), dataset_csv (archivos CSV), explore (búsqueda), featuremodel (modelos individuales), flamapy (análisis), hubfile (archivos), profile (perfiles), public (páginas públicas), recommendations (recomendaciones), team (colaboración), webhook (CI/CD), y zenodo (integración científica).

El `ModuleManager` implementa descubrimiento y registro automático de módulos, escaneando el directorio y registrando dinámicamente los blueprints sin modificar el código central. Cada módulo incluye models, repositories, services, routes, forms, templates, assets y tests.

##### 2.3 Modelo de Datos

Las entidades principales incluyen: **User** (con autenticación de dos factores TOTP y sistema de roles: admin, curator, standard, guest), **DataSet** (con metadatos Zenodo completos y métricas), **FeatureModel** (modelos Games con análisis), **Author** (con soporte ORCID), y **PublicationType** (enumeración de 15+ tipos científicos).

##### 2.4 Infraestructura

Utiliza Docker Compose orquestando servicios: web (Flask/Gunicorn), db (MariaDB), nginx (proxy reverso), selenium-grid (testing E2E), y fakenodo (simulador Zenodo). Incluye configuraciones para desarrollo, producción básica, producción con SSL/TLS, y webhooks.

#### 3. Descripción Funcional

##### 3.1 Autenticación y Autorización

Implementa seguridad robusta con hashing PBKDF2, autenticación 2FA con TOTP, gestión de sesiones con Flask-Login, sistema de roles multinivel, y soporte OAuth mediante Authlib. Los flujos cubren registro, login con 2FA opcional, recuperación de contraseña, y gestión de perfil.

##### 3.2 Gestión de Datasets

Núcleo funcional con operaciones de carga (drag-and-drop con Dropzone.js), gestión completa de metadatos (título, descripción, tipo de publicación, tags, autores con ORCID), exploración (búsqueda full-text y filtrado), visualización de modelos Games con estadísticas, descarga en múltiples formatos (Game, SPLOT, Glencoe, CNF/DIMACS), y versionado mediante DOI mapping.

##### 3.3 Análisis con Flamapy

El módulo flamapy expone endpoints REST para validación sintáctica y semántica de Games, y transformaciones a formatos Glencoe, SPLOT y CNF. Integración dual: server-side para operaciones complejas y client-side mediante Pyodide para análisis ligeros en navegador.

##### 3.4 Integración Fakenodo

Gestiona publicación científica(Fakenodo), creación y publicación de depositions, generación de DOI, sincronización bidireccional de metadatos, y carga de archivos con validación. Flujo completo desde metadatos hasta obtención de DOI.

##### 3.5 Recomendaciones

Sistema de filtrado colaborativo que analiza patrones de visualización, calcula similitud entre usuarios (cosine similarity), y genera recomendaciones personalizadas en homepage y páginas de dataset.

##### 3.6 Colaboración y Webhooks

Módulo team permite crear equipos con roles diferenciados y compartir datasets. Webhooks soporta GitHub, GitLab y Bitbucket con validación HMAC-SHA256 para despliegue automático.

#### 4. Aspectos Técnicos

##### 4.1 Core Framework

`BaseBlueprint` extiende Flask Blueprint con path resolution automático e inyección de contexto. Los gestores (ConfigManager, ModuleManager, ErrorHandlerManager, LoggingManager) centralizan configuración, registro de módulos, manejo de errores y logging.

##### 4.2 Patrones de Diseño

`BaseRepository` proporciona CRUD genérico mientras `BaseService` encapsula lógica de negocio. Testing comprensivo con pytest (unit/integration), Selenium (E2E), y Locust (carga), con cobertura >80% mediante Coverage.py.

##### 4.3 Herramienta Rosemary CLI

CLI personalizada con 15+ comandos para gestión de base de datos (reset, seed, migrate), testing (test, coverage, selenium, locust), desarrollo (make:module, module:list, route:list, linter), y gestión (compose:env, update, clear:cache, clear:log). Implementa scaffolding automático de módulos con plantillas Jinja2.

##### 4.4 Calidad y Performance

Linting con Black 25.1.0 y Flake8 7.3.0. Optimizaciones: indexación de base de datos, eager loading, caching, static file serving con nginx, connection pooling. Producción con Gunicorn (4-8 workers), nginx con gzip, y MariaDB optimizado.

#### 5. Cambios y Desarrollos Realizados para el Proyecto

##### 5.1 Sistema de Roles y Permisos
Implementación de sistema de roles completo con migración `3ee1a952a660` que añade columna `role` a tabla user. Define cuatro roles (admin, curator, standard, guest) con decoradores de protección de rutas y lógica de autorización en servicios. Permite gestión granular de permisos esencial para administración de contenido científico.

##### 5.2 Autenticación de Dos Factores (2FA)
Integración TOTP con campos `totp_secret` y `two_factor_enabled` en modelo User. Incluye generación de QR codes para Google Authenticator, validación de tokens en login, y opcionalidad usuario. Mejora significativa de seguridad especialmente para curadores y administradores.

##### 5.3 Sistema de Recomendaciones
Módulo completo de filtrado colaborativo analizando patrones de visualización con algoritmo de similitud entre usuarios. Integrado en homepage y páginas de dataset con variable `RECOMMENDATIONS_ENABLED`. Aumenta descubrimiento de datasets y visibilidad de contenido.

##### 5.4 Herramienta CLI Rosemary
CLI personalizada con 15+ comandos para automatización de desarrollo. Scaffolding automático de módulos, gestión simplificada de base de datos/tests/linting, integración Docker Compose, y sistema de plantillas Jinja2. Reduce drásticamente tiempo de desarrollo, estandariza código, facilita onboarding.

##### 5.5 Múltiples Formatos de Exportación
Endpoints para transformación Games a Glencoe, SPLOT y CNF/DIMACS utilizando transformadores Flamapy con descarga directa. Aumenta interoperabilidad con otras herramientas y amplía base de usuarios.

##### 5.6 Sistema de Comentarios en Datasets
Servicio `comment_service.py` con CRUD de comentarios, sistema de hilos (replies), moderación por curator/admin, y notificaciones a autores. Fomenta colaboración científica y construcción de comunidad.

##### 5.7 Integración Fakenodo
Simulador Zenodo como aplicación Flask separada con API compatible, Dockerfile específico, auto-discovery de gateway Docker, y configuración via `FAKENODO_URL`. Permite desarrollo sin dependencia de Zenodo Sandbox, acelera ciclo de desarrollo, facilita testing automatizado.

##### 5.8 Sistema de Métricas y Estadísticas
Modelos `DSMetrics` y `FMMetrics` con cálculo automático de número de modelos, características y métricas solver. Visualización en dashboard y exportación para análisis externo. Proporciona insights valiosos y mejora transparencia.

##### 5.9 Dockerfiles Multi-stage
Refactorización con builds multi-stage específicos: dev (hot-reload), prod (minimal), render (Render.com), webhook (CI/CD). Layer caching efectivo con reducción >40% en tamaño de imágenes. Reduce tiempo de build, costos de almacenamiento, mejora velocidad de despliegue.

##### 5.10 Sistema de Webhooks
Módulo webhook con endpoints POST, validación HMAC-SHA256, triggers de despliegue automático, logging detallado, y soporte GitHub/GitLab/Bitbucket. Automatiza despliegues y reduce intervención manual.

##### 5.11 Gestión Avanzada de Migraciones
Scripts de entrypoint con detección automática de estado, stamping inteligente, `wait-for-db.sh`, inicialización de DB testing separada, y rollback automático. Reduce errores de despliegue y mejora experiencia de desarrollo.

##### 5.12 Templates Modulares
`base_template.html` como maestra, sistema de bloques Jinja2, macros para componentes comunes, e inyección automática de contexto. Mantiene consistencia visual, reduce duplicación HTML, facilita cambios globales UI.

#### 6. Conclusión

Games Hub es una plataforma integral y moderna para gestión de feature models en investigación de ingeniería de software. Su arquitectura modular basada en Flask y SQLAlchemy proporciona base sólida para crecimiento futuro.

Los desarrollos realizados —sistema de roles, 2FA, recomendaciones, CLI Rosemary— demuestran enfoque en usabilidad, seguridad y eficiencia. La integración con Zenodo y Flamapy, junto con múltiples formatos de exportación, posicionan a Games Hub como herramienta valiosa para la comunidad de investigación.

La arquitectura de contenedores Docker con múltiples configuraciones garantiza flexibilidad operacional desde desarrollo hasta producción con SSL/TLS. El énfasis en testing automatizado (unit, integration, E2E) con cobertura >80% asegura calidad y estabilidad.

En resumen, Games Hub es un sistema robusto, escalable y bien estructurado que cumple con principios de Ciencia Abierta, proporcionando a la comunidad científica una plataforma confiable para compartir, explorar y analizar modelos de características en formato Games.

## Visión global del proceso de desarrollo
La metodología adoptada para el desarrollo del presente proyecto se fundamenta en los principios de las metodologías ágiles y la cultura DevOps, priorizando la entrega continua de valor, la transparencia en la gestión de tareas y la automatización de los procesos de calidad. El flujo de trabajo diseñado busca minimizar la fricción entre la planificación y la ejecución técnica, estableciendo un pipeline robusto que conecta la gestión de la demanda (issues) con el despliegue de software funcional.
Para garantizar la integridad del código y la coordinación del equipo, se ha establecido una dinámica estricta que abarca desde la concepción de una unidad de trabajo (Work Item o WI) hasta su puesta en producción. Este proceso integra herramientas de control de versiones (Git/GitHub), gestión de proyectos (Tableros Kanban) y sistemas de automatización (CI/CD), orquestados bajo una política de ramas específica.

### Entorno de desarrollo
Games Hub ha sido desarrollado como un proyecto colaborativo utilizando un entorno de desarrollo moderno, robusto y escalable, alineado con las buenas prácticas de la ingeniería de software. El diseño del entorno tiene como objetivo principal facilitar el trabajo en equipo, garantizar la reproducibilidad de los despliegues y minimizar los problemas derivados de diferencias entre sistemas operativos, versiones de dependencias o configuraciones locales.

El proyecto está preparado para soportar múltiples modalidades de desarrollo, permitiendo a los miembros del equipo trabajar tanto en entornos locales nativos como en entornos virtualizados o completamente containerizados. Esta flexibilidad favorece la incorporación de nuevos desarrolladores y permite adaptar el flujo de trabajo a distintos contextos técnicos.

---

#### Tecnologías y Versiones Utilizadas

El backend de la aplicación está desarrollado en **Python 3.12**, elegido por su rendimiento, estabilidad y amplio ecosistema. Sobre este lenguaje se utiliza **Flask 3.1.1** como framework web principal, permitiendo una arquitectura modular basada en blueprints y separación clara de responsabilidades.

La persistencia de datos se gestiona mediante **SQLAlchemy 3.1.1**, que actúa como capa de abstracción de la base de datos. El sistema gestor de bases de datos utilizado es **MariaDB 10.5 o superior**, seleccionado por su fiabilidad y compatibilidad con MySQL.

Para la gestión de entornos reproducibles se emplea **Docker**, acompañado de **Nginx 1.29.1** como servidor web y proxy inverso, y **Gunicorn 23.0.0** como servidor WSGI para producción. La gestión de migraciones se realiza con **Alembic 1.16.4**, y el control de calidad del código se apoya en herramientas como **Pytest**, **Black** y **Flake8**.

---

#### Entornos de Desarrollo Soportados

El proyecto soporta tres entornos de desarrollo principales.

##### Desarrollo con Docker (Recomendado)

El desarrollo con Docker es el método preferido para el trabajo colaborativo. Utiliza Docker Compose para orquestar los distintos servicios que componen la aplicación:

* Contenedor de la aplicación Flask (Python 3.12)
* Contenedor de MariaDB para la base de datos
* Contenedor de Nginx como servidor web
* Contenedor de Selenium Hub para pruebas automatizadas

Este enfoque garantiza que todos los desarrolladores trabajen en un entorno idéntico, eliminando inconsistencias entre máquinas. Los datos se almacenan en volúmenes persistentes y el código fuente se monta en caliente, permitiendo un desarrollo iterativo eficiente.

---

#### Instalación del Entorno de Desarrollo

##### Opción 1: Instalación con Docker (Recomendada)

1. **Clonar el repositorio**

   ```bash
   git clone https://github.com/EGC-games-hub/games-hub.git
   cd games-hub
   ````

2. **Copiar el archivo de variables de entorno**

   ```bash
   cp .env.docker.example .env
   ```

3. **Construir y levantar los contenedores**

   ```bash
   cd docker
   docker-compose -f docker-compose.dev.yml up --build
   ```

4. **Acceso a los servicios**

   * Aplicación web: [http://localhost:5000](http://localhost:5000)
   * Selenium Hub: [http://localhost:4444](http://localhost:4444)

Este método instala automáticamente todas las dependencias, configura la base de datos y deja la aplicación lista para su uso.

---

##### Opción 2: Desarrollo Local Nativo

Esta opción está orientada a desarrolladores que prefieren trabajar directamente en su sistema sin utilizar Docker.

1. **Clonar el repositorio**

   ```bash
   git clone https://github.com/EGC-games-hub/games-hub.git
   cd games-hub
   ```

2. **Crear y activar el entorno virtual**

   ```bash
   python -m venv venv
   source venv/bin/activate
   ```

3. **Instalar dependencias**

   ```bash
   pip install -r requirements.txt
   ```

4. **Copiar el archivo de configuración local**

   ```bash
   cp .env.local.example .env
   ```

5. **Configurar la base de datos**

   ```sql
   CREATE DATABASE uvlhubdb;
   CREATE USER 'uvlhubdb_user'@'localhost' IDENTIFIED BY 'uvlhubdb_password';
   GRANT ALL PRIVILEGES ON uvlhubdb.* TO 'uvlhubdb_user'@'localhost';
   FLUSH PRIVILEGES;
   ```

6. **Ejecutar migraciones**

   ```bash
   flask db upgrade
   ```
7. **Arrancar fakenodo**
 
   ```bash
   cd fakenodo
   python3 app.py
   ```

8. **Iniciar la aplicación**

   ```bash
   flask run --host=0.0.0.0 --reload --debug
   ```

La aplicación estará disponible en `http://localhost:5000`.

---

##### Opción 3: Desarrollo con Vagrant

El entorno Vagrant está diseñado para sistemas donde Docker no es viable.

1. **Instalar Vagrant y VirtualBox**

2. **Iniciar la máquina virtual**

   ```bash
   cd vagrant
   vagrant up
   ```

La provisión se realiza automáticamente mediante playbooks de Ansible, instalando el sistema operativo base, MariaDB, Python y todas las dependencias necesarias para ejecutar el proyecto.

---

#### Herramientas de Calidad y Testing

El proyecto incorpora herramientas para garantizar un alto nivel de calidad del código:

* **Black**: formateador automático con longitud máxima de línea de 120 caracteres
* **Flake8**: análisis estático para detección de errores y problemas de estilo
* **Autoflake**: eliminación de importaciones no utilizadas
* **Pytest**: framework de testing automatizado
* **Coverage**: medición de cobertura de código
* **Locust**: pruebas de carga y rendimiento

---

#### Configuración y Automatización

La configuración del sistema se basa en variables de entorno definidas en archivos `.env`. Se proporcionan archivos de ejemplo para desarrollo con Docker, desarrollo local y producción. Estos archivos incluyen credenciales de base de datos, configuraciones de servicios externos y parámetros específicos de cada entorno.

Gracias a esta estructura, la instalación del proyecto permite automatizar la configuración, ejecución de migraciones, inicialización de servicios externos y carga de datos de prueba, reduciendo errores manuales y facilitando la puesta en marcha del entorno de desarrollo.

### Ejercicio de propuesta de cambio
El cambio que proponemos es el cambio del color de la barra lateral de la página a un color celeste.
Para realizar el cambio de un color en una clase siguiendo el flujo de trabajo, el proceso comienza con la creación de la issue que describa de forma precisa la modificación requerida y sus criterios de aceptación, garantizando así la trazabilidad del cambio. A partir de dicha issue, se crea una rama específica desde trunk siguiendo la convención feat-nombreDeLaIssue, y la tarjeta asociada se mueve a In Progress en el tablero Kanban. El desarrollador implementa entonces la modificación del color de la barra lateral, asegurándose de mantener la coherencia del código. Una vez validado el cambio en local, se realiza el merge de la rama a trunk, lo que dispara el pipeline de CI para verificar compilación, ejecución de tests y cobertura. Si el pipeline finaliza con éxito, el sistema procede al despliegue automático mediante CD y, tras confirmarse que el cambio está operativo en el entorno objetivo, la issue se mueve a Done, considerándose la tarea completada conforme a la Definition of Done del proyecto.

### Conclusiones y trabajo futuro

#### Conclusiones

El análisis del proceso de desarrollo implementado en **Games-hub** permite concluir que la adopción de una cultura **DevOps** integrada con metodologías ágiles ha sido determinante para el éxito organizativo del proyecto. La estructuración de un *pipeline* automatizado de CI/CD ha garantizado la trazabilidad total del software, vinculando de forma efectiva la gestión de la demanda (Issues/Kanban) con el despliegue técnico, tal como se validó en el ejercicio práctico de modificación de la interfaz.

A nivel de infraestructura, la estrategia de **containerización con Docker** ha resuelto eficazmente los problemas de inconsistencia entre entornos, asegurando que el código desarrollado en local sea funcionalmente idéntico al de producción. Asimismo, la imposición de estándares de calidad mediante herramientas automatizadas (**Black, Flake8, Pytest**) ha permitido desacoplar la calidad del código de la disciplina individual, estableciendo un flujo de trabajo robusto, reproducible y escalable que minimiza la fricción técnica en el equipo.

#### Trabajo futuro

Aunque el entorno de desarrollo actual es funcional y moderno, se proponen las siguientes mejoras para el próximo curso orientadas a perfeccionar la infraestructura y el ciclo de vida del desarrollo (que no están implementadas en el sistema entregado):

* **Orquestación con Kubernetes:** Evolucionar el despliegue actual basado en Docker Compose hacia un clúster de Kubernetes. Esto permitiría gestionar mejor la escalabilidad y la recuperación automática de los contenedores en un entorno de producción real.
* **Monitorización y Observabilidad:** Integrar herramientas como **Prometheus y Grafana** para la monitorización en tiempo real de los contenedores y recursos del servidor, superando el sistema actual que se limita a *logging* y pruebas de carga puntuales con Locust.
* **Análisis de Seguridad en el Pipeline (DevSecOps):** Incorporar herramientas de análisis estático de seguridad (SAST) y análisis de composición de software (SCA) en el flujo de CI, para detectar vulnerabilidades en el código y en las dependencias de Python antes de que lleguen a la rama principal.
* **Infraestructura como Código (IaC):** Implementar herramientas como **Terraform** o **Ansible** (más allá del uso actual en Vagrant) para aprovisionar y gestionar la infraestructura de la nube de manera declarativa, evitando configuraciones manuales de servidores.