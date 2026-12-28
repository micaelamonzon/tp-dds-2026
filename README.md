# Código a Voluntad — Trabajo Práctico Integrador (DDSO 2C 2026)

Plataforma web de código libre desarrollada para la cátedra de **Desarrollo de Software (UTN FRBA)**. Su objetivo es conectar **colectivos** (fundaciones, ONGs, asambleas y asociaciones barriales) que necesitan desarrollar software profesional sin fines de lucro, con **personas colaboradoras** dispuestas a aportar sus conocimientos y tiempo.

> **Estado del proyecto:** Completo y aprobado (Entregas 1, 2 y 3 + Requerimientos adicionales).

## Arquitectura y Tecnologías

El sistema sigue una arquitectura **cliente-servidor web (cliente pesado)** dividida en capas, pensada para un despliegue simple y de bajo costo (con soporte para contenedores Docker).

* **Backend:**
  * Node.js & Express (API REST / JSON)
  * MongoDB (base de datos NoSQL documental)
  * Jest (testing unitario de dominio/servicios e integración de controladores)
  * Swagger (documentación de la API REST)
* **Frontend:**
  * React
  * Axios (cliente HTTP)
  * Tests de integración en el frontend
* **Infraestructura y control de versiones:**
  * Git & GitHub (flujo colaborativo basado en Git Flow)
  * Docker (contenedores para backend y MongoDB)

## Funcionalidades Implementadas

El desarrollo se llevó a cabo en tres entregas iterativas:

### 1. Gestión del Dominio y API REST Base

* Arquitectura en capas con entidades de dominio: **Colectivos**, **Proyectos**, **Habilidades**, **Personas Colaboradoras**, **Perfiles**, **Postulaciones**, **Colaboraciones** y **Logros**.
* Endpoint de **Health Check** y documentación con **Swagger**.
* Cierre manual de proyectos (impidiendo nuevas postulaciones o colaboraciones).

### 2. Persistencia, Perfiles y Notificaciones

* Persistencia completa en **MongoDB** y scripts semilla (*seeds*) para carga inicial.
* **Perfiles por proyecto:** definición de habilidades requeridas y opcionales, tipo de compromiso (horas totales/semanales/mensuales) y modalidad de colaboración.
* **Contribuciones anónimas** y gestión interna de **medios de contacto** (email, WhatsApp, SMS).
* **Búsquedas cruzadas:** colectivos buscando colaboradoras compatibles y colaboradoras buscando proyectos afines.
* **Notificaciones internas** con replicación por medios externos.
* **Trazabilidad de proyectos:** carga de porcentaje de avance, logros/hitos y enlaces al sistema en producción y repositorio público.

### 3. Autenticación, Postulaciones e Interfaz de Usuario (UI)

* **Login y autenticación** para rutas privadas con control de acceso (por ejemplo, protección de datos de contacto).
* **Flujo de postulaciones:** postulación a un perfil específico con búsqueda abierta, revisión manual (aceptar/rechazar) y límite opcional de vacantes.
* **Desanotación:** posibilidad de dar de baja colaboraciones tanto desde el colectivo como desde la persona colaboradora.
* **Interfaz reactiva completa:**
  * Registro y edición de organizaciones y personas colaboradoras.
  * CRUD de proyectos y vista de detalle con estado de avance, perfiles y enlaces.
  * Buscadores, mensajería interna y gestión de postulaciones.
  * Diseño responsivo, accesible (etiquetas ARIA, contrastes) y con feedback visual (loaders, estados de error y confirmación).

## Mi Participación en el Proyecto

Durante el desarrollo del Trabajo Práctico participé de forma transversal tanto en el **Backend** como en el **Frontend**, colaborando en la implementación de distintas funcionalidades a lo largo de las entregas, corrección de errores e integración entre capas.

Entre los **requerimientos adicionales** que desarrollé específicamente se destacan:

* **Publicación en LinkedIn:** Integración que permite a los colectivos vincular su cuenta y publicar automáticamente los logros y hitos de sus proyectos en LinkedIn (tanto al momento de crear el logro como de forma posterior desde el detalle del proyecto, con manejo de estados de conexión, vencimiento y feedback visual en la UI).
* **Webhooks para integraciones externas (Discord, Slack, etc.):** Implementación del sistema de eventos y despacho de webhooks que permite a los colectivos registrar una URL para recibir notificaciones automáticas ante eventos clave del sistema:
  * Nueva postulación (`POSTULACION_CREADA`)
  * Colaboración aceptada (`COLABORACION_ACEPTADA`)
  * Proyecto cerrado (`PROYECTO_CERRADO`)

## Estructura General del Repositorio

```text
/
├── packages/
│   ├── backend/
│   │   ├── domain/         # Entidades y reglas de negocio
│   │   ├── repositories/   # Acceso a datos (MongoDB)
│   │   ├── services/       # Lógica de negocio y despachador de webhooks
│   │   ├── routes/         # Endpoints HTTP/REST
│   │   └── tests/          # Tests unitarios y de integración (Jest)
│   └── frontend/
│       └── src/
│           ├── components/ # Componentes reutilizables
│           ├── features/   # Pantallas y módulos (proyectos, perfiles, etc.)
│           ├── hooks/      # Hooks personalizados (auth, LinkedIn, etc.)
│           └── service/    # Clientes HTTP (Axios)
└── README.md
