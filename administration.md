# Administración - EventFinder

## 1. Introducción

Este documento describe los procedimientos y responsabilidades relacionadas con la administración del sistema EventFinder, enfocándose en la operación, mantenimiento y respuesta ante incidentes.

## 2. Roles y Responsabilidades

### 2.1. Administrador de Sistema
- Monitorizará el estado general de la aplicación, incluyendo la salud de los servicios backend, la base de datos y los procesos de recolección de datos.
- Responderá a las alertas generadas por fallos persistentes en el scraping de eventos (ver FR-025).
- Gestionará las configuraciones de alto nivel de la aplicación.

## 3. Operaciones y Mantenimiento

### 3.1. Monitorización de Datos
- **Proceso:** El sistema de EventFinder monitorizará continuamente el éxito de los procesos de scraping de eventos.
- **Manejo de Fallos:**
    - **Fallos Temporales:** Los fallos aislados o temporales en la recolección de datos (ej. problemas de red puntuales) serán reintentados automáticamente por el sistema sin generar alertas.
    - **Fallos Persistentes/Recurrentes:** Si el proceso de scraping experimenta fallos de manera continua o durante un período de tiempo predefinido (ej. más de X fallos en Y horas), el sistema generará una alerta.
- **Notificación de Fallos Persistentes:** Las alertas por fallos persistentes se enviarán a la dirección de correo electrónico configurada para el administrador del sistema. Esta notificación incluirá detalles sobre la naturaleza del fallo y la fuente de datos afectada, para facilitar el diagnóstico y la resolución.
- **Frecuencia de Notificación:** Para evitar la sobrecarga de alertas, las notificaciones de fallos persistentes se escalarán tras un número determinado de eventos de fallo o un tiempo de inactividad de la fuente de datos.

### 3.2. Diagnóstico de Problemas
- El registro detallado de los eventos de scraping (tanto exitosos como fallidos) se mantendrá para facilitar el diagnóstico de problemas.
- El administrador deberá revisar los logs del sistema de forma periódica y especialmente cuando reciba una alerta de fallo persistente.

## 4. Procedimientos de Respuesta a Incidentes

### 4.1. Fallo en Scraping de Eventos
1.  **Recepción de Alerta:** El administrador recibe una notificación por correo electrónico indicando un fallo persistente en el scraping de eventos.
2.  **Verificación:** El administrador accede a los logs del sistema para determinar la causa raíz del problema (ej. cambios en la estructura HTML de la web fuente, bloqueo de IP, errores de autenticación, etc.).
3.  **Ajuste/Corrección:**
    *   Si el problema es temporal o de fácil solución (ej. un bloqueo IP que se resuelve), se verifica que el sistema retome la operación normal.
    *   Si el problema se debe a cambios en la web fuente, se requiere una actualización del script de scraping.
    *   Si el problema es más complejo, se escala al equipo de desarrollo correspondiente.
4.  **Resolución:** Una vez corregido el o los problemas, se verifica que el scraping vuelva a funcionar correctamente y los datos se actualicen. Se actualiza el estado del incidente en el sistema de seguimiento y se notifica al equipo pertinente.

## 5. Base de Datos de Eventos

- La base de datos deberá ser lo suficientemente robusta para manejar la ingesta de datos provenientes del scraping y tener la capacidad de manejar posibles inconsistencias o duplicados.

---
*Este documento es un artefacto vivo y puede ser actualizado a medida que el proyecto evoluciona.*