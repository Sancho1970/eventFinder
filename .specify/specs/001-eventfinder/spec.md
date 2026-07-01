# Especificación Funcional - EventFinder

## 1. Introducción

**Nombre del Proyecto:** EventFinder

**Propósito:** EventFinder es una plataforma diseñada para ayudar a los usuarios a descubrir eventos y congresos relevantes según sus intereses específicos, facilitando la planificación y asistencia a conferencias y citas importantes en diversas áreas del conocimiento. Adicionalmente, proporciona notificaciones periódicas de nuevos eventos.

**Problema que Resuelve:** El principal problema que aborda EventFinder es la dificultad que enfrentan los profesionales e interesados en encontrar de manera proactiva y centralizada eventos que se alineen con sus criterios personales y profesionales. Sin una solución proactiva, los usuarios pueden perderse oportunidades de networking, aprendizaje y desarrollo.

## 2. Usuarios

Los usuarios principales de EventFinder son profesionales, académicos, investigadores y cualquier persona interesada en asistir a eventos (congresos, conferencias, workshops) en áreas específicas. Los usuarios necesitarán poder configurar sus preferencias de búsqueda y notificación.

## 3. User Stories

Los siguientes son los *user stories* que describen las funcionalidades principales de EventFinder desde la perspectiva del usuario:

*   **Como usuario, quiero poder buscar eventos por zona geográfica, para encontrar conferencias que se celebren cerca de mí o en un lugar de mi interés.**
*   **Como usuario, quiero poder filtrar eventos por temáticas específicas (ej. IA, ciberseguridad, blanqueo de capitales, telecomunicaciones), para descubrir congresos relacionados con mi campo profesional o áreas de interés académico.**
*   **Como usuario, quiero poder especificar conferenciantes de interés, para asegurarme de que los eventos que se me sugieren cuentan con ponentes que admiro o cuyo contenido quiero escuchar.**
*   **Como usuario, quiero poder combinar mis criterios de búsqueda (zona geográfica, temario, conferenciantes), para obtener una lista de eventos altamente personalizada y relevante.**
*   **Como usuario, quiero ver una lista clara de los eventos que cumplen todos mis criterios, para poder decidir a cuáles asistir y planificar mi agenda.**
*   **Como usuario, quiero poder configurar y guardar búsquedas periódicas con mis criterios de interés, para recibir notificaciones automáticas de nuevos eventos sin tener que buscarlos manualmente.**
*   **Como usuario, quiero poder especificar mi dirección de correo electrónico y la frecuencia deseada (diaria, semanal), para recibir resúmenes de eventos relevantes directamente en mi bandeja de entrada.**

## 4. Requisitos Funcionales

Los siguientes son los requisitos funcionales detallados que soportan las User Stories:

### 4.1. Gestión de Búsqueda de Eventos

*   FR-001: El sistema deberá permitir al usuario especificar un criterio de búsqueda de "Zona Geográfica".
    *   Detalle: La zona geográfica puede ser un país, una región, una ciudad, o un radio cercano a una ubicación dada.
*   FR-002: El sistema deberá permitir al usuario especificar uno o múltiples criterios de búsqueda de "Temario" (categorías de eventos).
    *   Detalle: Los temarios deben ser predefinidos o permitir la adición de tags/palabras clave. Ejemplos: IA, Ciberseguridad, Blanqueo de Capitales, Telecomunicaciones.
*   FR-003: El sistema deberá permitir al usuario especificar uno o múltiples "Conferenciantes de Interés".
    *   Detalle: Los nombres de los conferenciantes deben ser buscables.
*   FR-004: El sistema deberá poder procesar una solicitud de búsqueda que combine los tres criterios (Zona Geográfica, Temario, Conferenciantes de Interés).
*   FR-005: Al ejecutar una búsqueda (manual o periódica), el sistema deberá devolver una lista de eventos que cumplan *todos* los criterios especificados.
*   FR-006: Para cada evento listado, el sistema deberá mostrar como mínimo: Nombre del evento, Fecha(s), Ubicación, y una breve descripción o los temarios principales.
*   FR-007: El sistema deberá permitir al usuario refinar o modificar los criterios de búsqueda.

### 4.2. Gestión de Búsquedas Periódicas y Notificaciones

*   FR-008: El sistema deberá permitir al usuario guardar una configuración de búsqueda (combinando Zona Geográfica, Temario, Conferenciantes) como una "Búsqueda Periódica".
*   FR-009: Para cada "Búsqueda Periódica" guardada, el usuario deberá poder definir una frecuencia (ej. diaria, semanal, cada X días). La configuración de estas frecuencias deberá ser flexible.
*   FR-010: El sistema deberá ejecutar estas "Búsquedas Periódicas" de forma autónoma según la frecuencia configurada.
*   FR-011: El sistema deberá permitir al usuario configurar una dirección de correo electrónico para recibir notificaciones.
*   FR-012: El sistema deberá enviar un correo electrónico a la dirección configurada del usuario con los resultados de una "Búsqueda Periódica" cuando se detecten nuevos eventos que coincidan con los criterios.
*   FR-013: El contenido del correo electrónico deberá incluir un resumen claro de los eventos encontrados, con un enlace para ver más detalles en la plataforma EventFinder.
*   FR-014: El usuario deberá poder habilitar o deshabilitar el envío de correos para sus búsquedas periódicas de forma individual.

### 4.3. Gestión de Eventos (Base de Datos)

*   FR-015: El sistema deberá almacenar información detallada de los eventos, incluyendo: Nombre, Descripción, Fechas (inicio y fin), Ubicación (zona geográfica/dirección), Temarios/Categorías asociadas, Lista de Conferenciantes.
*   FR-016: Se deberá definir cómo se poblará esta base de datos de eventos (ej. scraping, API externas, entrada manual). (Nota: Esto se detallará más en la fase de Plan, pero es importante mencionarlo aquí como requisito implícito).

### 4.4. Criterios de Éxito

*   CRIT-001: El usuario puede configurar una búsqueda periódica y recibir notificaciones por correo electrónico dentro de 3 pasos/interacciones.
*   CRIT-002: La lista de resultados de búsqueda (manual o periódica) es percibida como precisa y útil por el 80% de los usuarios encuestados en pruebas de usabilidad temprana.
*   CRIT-003: La cobertura de eventos relevantes en las zonas geográficas y temáticas principales es superior al 70% de los eventos conocidos. (Esto se validaría en fases posteriores, pero es una meta de calidad).
*   CRIT-004: El sistema es capaz de realizar búsquedas periódicas según la frecuencia configurada y enviar correos de notificación de manera fiable.
