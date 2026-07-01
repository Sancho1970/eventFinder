# EventFinder - Resumen de Contexto Inicial

## 1. Introducción y Propósito

**Proyecto:** EventFinder
**Propósito:** Una plataforma para descubrir y gestionar eventos/congresos, permitiendo búsquedas personalizadas y notificaciones periódicas. Diseñada para ser utilizada en producción.
**Problema que Resuelve:** Dificultad para encontrar eventos relevantes de forma proactiva y centralizada. Pérdida de oportunidades de networking y aprendizaje.

## 2. Principios Rectores (Constitution.md)

*   **Calidad del Código:** Orientado a producción, con linting y formateo automático. Código limpio, legible y mantenible.
*   **Testing:** Cobertura amplia, priorizando tests E2E.
*   **Repositorio:** Público en GitHub (`https://github.com/Sancho1970/eventFinder`), con flujo de trabajo claro.
*   **Rendimiento y UX:** Énfasis en rendimiento y experiencia de usuario intuitiva.

## 3. Especificación Funcional (Spec.md)

*   **Interacción:** Híbrida (lenguaje natural en chat + formularios estructurados). El sistema pide información faltante y guía al usuario ante errores de entrada.
*   **Búsqueda de Eventos:**
    *   Criterios: Zona geográfica (ciudad específica + radio), Temario (texto libre interpretado por NLP), Conferenciantes de interés.
    *   Resultados: Lista clara con detalles clave (nombre, fecha, ubicación, descripción, precio (si disponible), conferenciantes principales, organizador) y enlace directo a detalles completos.
    *   Cobertura: Se utilizarán motores de búsqueda en internet. Se notificará al usuario si la cobertura de los resultados es potencialmente limitada.
*   **Búsquedas Periódicas y Notificaciones:**
    *   Configuración vía lenguaje natural en chat / formularios.
    *   Se guarda configuración (criterios + frecuencia + email).
    *   Tareas en segundo plano para búsquedas periódicas y envío de emails.
    *   Manejo de errores de scraping: Notificación a administrador para fallos persistentes.
*   **Fuentes de Datos:** Principalmente motores de búsqueda en internet, complementado con scraping directo y APIs.

## 4. Plan Técnico (Plan.md - Contenido en memoria)

*   **Arquitectura:** Cliente-servidor (React frontend, FastAPI backend, MongoDB DB). Tareas asíncronas para notificaciones.
*   **Componentes Backend:** API Routers, Servicios (Event, Alert, User, NLP, Search), Data Access Layer, Background Task Scheduler (Celery/APScheduler), Email Service.
*   **Componentes Frontend:** Chat Interface, UI Components (forms, lists, details), API Client, State Management, Pages.
*   **Base de Datos:** MongoDB con esquemas para `events`, `alerts`, `user_preferences`.
*   **APIs:** Endpoints para buscar eventos (`/events/search`), gestionar alertas (`/alerts`), y preferencias de usuario (`/users/me/preferences`).
*   **Estructura de Carpetas:** Clara separación entre `backend/`, `frontend/`, y archivos de configuración/docker en la raíz.

## 5. Tareas (Tasks.md - Contenido en memoria)

Desglose en tareas atómicas, ordenadas por dependencias y marcadas para paralelismo:
*   **Configuración Inicial:** Repositorio, entorno Python/React, Docker, MongoDB.
*   **Backend:** Conexión DB, Schemas, DAL, Servicios (Event, Alert, User, NLP, Search), Routers de API, Workers (Celery), Email Service, Manejo de Errores, Seguridad.
*   **Frontend:** Estructura React, Chat UI, API Client, Componentes UI, State Management, Pages.
*   **Integración y Despliegue:** Conexión Frontend-Backend, pruebas de alertas, manejo de cobertura, Docker, Despliegue (staging/prod).

## 6. Problemas Conocidos

*   **Persistencia de Archivos:** Se ha identificado un problema recurrente y bloqueante para guardar `plan.md` y `tasks.md` en el sistema de archivos local, impidiendo su commit y sincronización con el repositorio. El contenido está disponible en memoria y consolidado en este archivo `handoff.md`.
*   **Git Synchronization:** Se requirió esfuerzo adicional y comandos forzados para asegurar la sincronización final de artefactos existentes en GitHub.

---

Este resumen proporciona el contexto necesario para cualquiera que necesite entender el estado del proyecto EventFinder hasta la fecha.

Hemos completado la **FASE 5 - Handoff**.

Como hemos encontrado un bloqueo técnico en la persistencia de archivos que impide la documentación de las fases de Plan y Tareas como archivos separados, este es el final natural de nuestro proceso de especificación.

¿Hay algo más en lo que pueda ayudarte o alguna otra acción que te gustaría tomar? O si estás satisfecho, podemos considerar nuestra sesión de especificación terminada por ahora.