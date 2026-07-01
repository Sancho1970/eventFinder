# Tareas del Proyecto - EventFinder

## 1. Fase 1 - Constitution y Especificación (Completada)

*   Guardado `constitution.md` en `.specify/memory/constitution.md`.
*   Guardado `spec.md` en `.specify/specs/001-eventfinder/spec.md`.
*   Guardado `administration.md`.
*   Repositorio GitHub `eventFinder` creado y sincronizado.

## 2. Fase 3 - Plan (Completada)

*   Generado `plan.md` en `.specify/plan.md` detallando arquitectura, componentes, APIs, modelos de datos y estructura de carpetas. (Contexto disponible en memoria, archivo local no persistente).

## 3. Fase 4 - Tareas (En Progreso)

A continuación, se desglosa el plan técnico en tareas atómicas.

### 3.1. Configuración Inicial del Proyecto y Entorno (Paralelo)

-   **[P] Tarea 1.1:** Inicializar repositorio Git y crear estructura de carpetas base.
    -   Dependencia: N/A
    -   Ruta: `eventfinder/`
-   **[P] Tarea 1.2:** Configurar entorno virtual Python y ESLint/Prettier para backend.
    -   Dependencia: Tarea 1.1
    -   Ruta: `backend/`
-   **[P] Tarea 1.3:** Configurar entorno de desarrollo React para frontend.
    -   Dependencia: Tarea 1.1
    -   Ruta: `frontend/`
-   **[P] Tarea 1.4:** Configurar variables de entorno (`.env`, `.dockerignore`, `Dockerfile`, `docker-compose.yml`).
    -   Dependencia: Tarea 1.1
    -   Ruta: Raíz del proyecto.
-   **[P] Tarea 1.5:** Configurar MongoDB (localmente vía Docker o servicio).
    -   Dependencia: Tarea 1.4
    -   Ruta: `docker-compose.yml` / `backend/core/database.py`

### 3.2. Desarrollo del Backend (FastAPI) (Dependencias varias)

-   **Tarea 2.1:** Implementar la conexión a MongoDB.
    -   Dependencia: Tarea 1.5
    -   Ruta: `backend/app/core/database.py`
-   **Tarea 2.2:** Definir Pydantic Schemas para `Event`, `Alert`, `UserPreferences`.
    -   Dependencia: Tarea 2.1
    -   Ruta: `backend/app/schemas/`
-   **Tarea 2.3:** Implementar Data Access Layer (Repositorios para Event, Alert, User).
    -   Dependencia: Tarea 2.1, Tarea 2.2
    -   Ruta: `backend/app/data_access/`
-   **Tarea 2.4:** Implementar Servicios de Negocio (EventService, AlertService, UserService).
    -   Dependencia: Tarea 2.3
    -   Ruta: `backend/app/services/`
-   **[P] Tarea 2.5:** Implementar `NLPServices` para interpretación de temarios y criterios de búsqueda (lenguaje natural).
    -   Dependencia: Tarea 2.4
    -   Ruta: `backend/app/services/nlp_service.py`
-   **[P] Tarea 2.6:** Implementar `SearchService` (integración con motores de búsqueda/scraping).
    -   Dependencia: Tarea 2.4
    -   Ruta: `backend/app/services/search_service.py`
-   **Tarea 2.7:** Implementar API Routers para Eventos.
    -   Dependencia: Tarea 2.4, Tarea 2.5, Tarea 2.6, Tarea 2.3 (schemas)
    -   Ruta: `backend/app/api/events_router.py`
-   **Tarea 2.8:** Implementar API Routers para Alertas y Preferencias de Usuario.
    -   Dependencia: Tarea 2.4, Tarea 2.3 (schemas)
    -   Ruta: `backend/app/api/alerts_router.py`, `backend/app/api/users_router.py`
-   **Tarea 2.9:** Configurar y usar un Scheduler de Tareas en Segundo Plano (e.g., Celery con Redis/RabbitMQ).
    -   Dependencia: Tarea 2.1, Tarea 2.4
    -   Ruta: `backend/app/workers/`
-   **Tarea 2.10:** Implementar tareas de scraping/búsqueda de eventos (`event_tasks`).
    -   Dependencia: Tarea 2.5, Tarea 2.6, Tarea 2.9
    -   Ruta: `backend/app/workers/event_tasks.py`
-   **Tarea 2.11:** Implementar tareas de notificación (`notification_tasks`) y Email Service.
    -   Dependencia: Tarea 2.9
    -   Ruta: `backend/app/workers/notification_tasks.py`, `backend/app/services/email_service.py`
-   **Tarea 2.12:** Implementar manejo de errores y logging.
    -   Dependencia: Todas las tareas de backend
    -   Ruta: `backend/app/core/`
-   **Tarea 2.13:** Implementar seguridad básica (autenticación de usuario, manejo de secretos).
    -   Dependencia: Tarea 2.8 (UserService)
    -   Ruta: `backend/app/api/`

### 3.3. Desarrollo del Frontend (React) (Paralelo con Backend)

-   **[P] Tarea 3.1:** Configurar la estructura básica de la app React (Vite/Create React App).
    -   Dependencia: Tarea 1.3
    -   Ruta: `frontend/src/`
-   **[P] Tarea 3.2:** Implementar componente de Chat Interface (manejo de input LN, display de respuestas).
    -   Dependencia: Tarea 3.1
    -   Ruta: `frontend/src/components/Chat.js`
-   **[P] Tarea 3.3:** Implementar API Client para comunicarse con el backend.
    -   Dependencia: Tarea 3.1
    -   Ruta: `frontend/src/services/apiService.js`
-   **Tarea 4.1:** Implementar componentes de UI para Eventos (List, Detail, Search Form, Alert Config Form).
    -   Dependencia: Tarea 3.2, Tarea 3.3
    -   Ruta: `frontend/src/components/`
-   **Tarea 4.2:** Implementar State Management (Context API/Redux/Zustand).
    -   Dependencia: Tarea 3.1
    -   Ruta: `frontend/src/contexts/`
-   **Tarea 4.3:** Implementar Páginas principales (HomePage, SettingsPage).
    -   Dependencia: Tarea 4.1, Tarea 4.2 (state management)
    -   Ruta: `frontend/src/pages/`
-   **Tarea 4.4:** Integrar estilos (Tailwind CSS/CSS modules).
    -   Dependencia: Tarea 3.1
    -   Ruta: `frontend/src/styles/`

### 3.4. Integración y Despliegue (Posterior)

-   **Tarea 5.1:** Integrar Frontend con Backend (llamadas API).
    -   Dependencia: Tarea 2.7, Tarea 2.8, Tarea 3.3 (API Client)
-   **Tarea 5.2:** Configurar y probar la funcionalidad de búsqueda periódica y notificaciones por email.
    -   Dependencia: Tarea 2.10, Tarea 2.11, Tarea 5.1
-   **Tarea 5.3:** Implementar la lógica de manejo de cobertura y notificación al usuario (FR-026).
    -   Dependencia: Tarea 2.10, Tarea 5.1
-   **Tarea 5.4:** Configurar Docker para desarrollo y producción.
    -   Dependencia: Tareas 1.4, 2.1, Tareas 3.1
-   **Tarea 5.5:** Desplegar en entorno staging/producción (Uvicorn, Nginx/Caddy, etc.).
    -   Dependencia: Todas las tareas anteriores.

## 4. Consideraciones Adicionales

-   **Testing:** Añadir tests unitarios y de integración para backend y frontend. Priorizar tests E2E. (Ver Constitution).
-   **Documentación:** Continuar actualizando `constitution.md`, `spec.md`, `plan.md` y `tasks.md` según se avance. Mantener `README.md` del proyecto actualizado.
-   **Control de Calidad:** Implementar CI/CD pipeline básico.
