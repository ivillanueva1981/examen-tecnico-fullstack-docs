# 📄 Documentación de Requerimientos y Análisis Técnico

Este documento define el alcance funcional, las restricciones operativas, los supuestos de arquitectura y las preguntas abiertas para el Sistema de Gestión de Tickets de Soporte, garantizando la sincronización entre el cliente Angular 21, la API REST en .NET C# y la base de datos `[soporte]` en SQL Server.

---

## ⚙️ 1. Requerimientos Funcionales (RF)

Los requerimientos funcionales definen las acciones específicas que los operadores y el sistema deben ser capaces de realizar en la plataforma:

*   **RF-01: Listado Centralizado de Incidencias:** El sistema debe desplegar de forma responsiva (Cards en móvil y Tabla en escritorio) las incidencias técnicas extrayendo los datos desde el endpoint `GET /api/tickets` consumiendo el objeto paginado `items`.
*   **RF-02: Filtros Reactivos Combinados en Tiempo Real:** El usuario debe poder realizar búsquedas por texto libre (Título o Descripción) y filtrar simultáneamente por los catálogos exactos provistos por el backend: Estado (`Abierto`, `EnProgreso`, `Cerrado`) y Prioridad (`Baja`, `Media`, `Alta`).
*   **RF-03: Visualización del Identificador Único:** Cada tarjeta o fila del listado debe exhibir de forma visible el folio correlativo del incidente utilizando la estructura `Ticket #{id}` mapeada del IDENTITY de SQL Server.
*   **RF-04: Formulario de Registro Técnico:** La plataforma debe proveer una pantalla dedicada para insertar nuevos incidentes enviando un método `POST` al backend. El formulario debe validar de forma reactiva que el Título tenga entre 5 y 120 caracteres, y la Descripción entre 15 y 2000 caracteres, bloqueando el guardado si las reglas no se cumplen.
*   **RF-05: Máquina de Estados Estricta:** En la vista de detalle, el sistema debe evaluar el estado actual del ticket y habilitar secuencialmente el botón de cambio de estado a través de una llamada `PATCH` enviando el body raw JSON `{"Status": "[Estado]"}`. El flujo obligatorio es: `Abierto` ➔ `EnProgreso` ➔ `Cerrado`. Un ticket `Cerrado` no admite más transiciones.
*   **RF-06: Bitácora e Historial de Comentarios:** El detalle de cada ticket debe cargar e intercalar cronológicamente las notas técnicas asociadas en la tabla `[dbo].[Comment]`. Así mismo, debe permitir insertar un nuevo comentario enviando un `POST` con un cuerpo minimalista compuesto únicamente por la propiedad `{"text": "[Contenido]"}`.

---

## 🔒 2. Requerimientos No Funcionales (RNF)

Los requerimientos no funcionales especifican criterios de operación, rendimiento, seguridad y calidad del software:

*   **RNF-01: Arquitectura Reactiva Eficiente:** El manejo de estados globales y locales del frontend (Carga, Errores y Datos) se debe resolver de forma atómica mediante **Angular Signals**, eliminando ciclos pesados de Change Detection clásico y optimizando el renderizado en Windows 11.
*   **RNF-02: Seguridad por Cabeceras de Auditoría:** Todas las peticiones HTTP que salgan desde Angular hacia la API deben interceptarse de manera transparente por un `HttpInterceptorFn` para inyectar obligatoriamente en el header las llaves de autenticación `X-User` (Nombre del operador) y `X-User-Id` (ID correlativo).
*   **RNF-03: Control Global y UX de Errores HTTP:** El sistema debe atrapar las respuestas con fallas del servidor e informar al usuario mediante alertas amigables (evitando alertas de consola crudas) mapeando: `400 Bad Request` (Error de validación), `401/403 Unauthorized` (Falta de permisos), `404 Not Found` (Recurso inexistente) y `500 Server Error` (Caída del backend).
*   **RNF-04: Diseño Adaptable (Mobile-First):** La interfaz gráfica debe ser 100% responsiva utilizando la grilla y utilidades de **Bootstrap 5**, garantizando una visualización correcta tanto en dispositivos móviles para técnicos en terreno como en monitores de escritorio para centros de monitoreo.
*   **RNF-05: Rendimiento por Carga Perezosa (Lazy Loading):** Los archivos y lógica de la característica de tickets no deben sobrecargar el arranque inicial de la aplicación; se deben estructurar en un archivo `tickets.routes.ts` secundario invocado mediante la propiedad `loadChildren` en las rutas maestras.

---

## 📌 3. Supuestos del Proyecto

Hipótesis técnicas tomadas como verdaderas para el diseño de la solución actual:

1.  **Supuesto de Autenticación Temporal:** Se asume que el sistema opera temporalmente con un usuario técnico cableado en memoria (`Id: 1, Nombre: 'Juan Pérez'`) dentro del interceptor para resolver los campos `NOT NULL` de la base de datos hasta que se implemente un módulo JWT real.
2.  **Supuesto de Idioma y Serialización:** Se asume que los estados del negocio almacenados en las columnas `Priority` y `Status` (nvarchar) están completamente en español y bajo la convención de cadenas directas (`Abierto`, `EnProgreso`, `Cerrado`).
3.  **Supuesto de Paginación en Memoria (Fase 1):** Se asume que en esta etapa el volumen de datos de la API permite extraer el arreglo completo en el cliente (`response.items`) y procesar las búsquedas combinadas mediante un Signal computado local sin saturar la memoria del navegador.
4.  **Supuesto de Certificados de Desarrollo:** Se asume que los entornos locales de los desarrolladores tienen instalados o aceptados los certificados SSL autofirmados de .NET Core para evitar bloqueos del navegador por directivas de `https://localhost`.

---

## ❓ 4. Preguntas Abiertas e Incógnitas de Negocio

Puntos pendientes de definición que podrían alterar el desarrollo de la siguiente fase del sistema:

1.  **¿Módulo de Productos Vinculado?:** En el script SQL Server provisto figura una tabla `[dbo].[Product]`. ¿Los tickets de soporte deberán asociarse obligatoriamente a un producto o software del catálogo en futuras pantallas?
2.  **¿Flujo de Reapertura de Tickets?:** Una vez que un ticket alcanza el estado final de `Cerrado`, ¿existirá algún rol supervisor capaz de reabrir el caso (`Cerrado` ➔ `Abierto`) o el cierre es estrictamente destructivo y definitivo?
3.  **¿Manejo de Carga de Archivos Adjuntos?:** ¿Se requerirá que los técnicos adjunten capturas de pantalla, logs o imágenes (tipo BLOB o Base64) tanto al crear el ticket como al emitir una nota en la bitácora de comentarios?
4.  **¿Estrategia de Paginación del Servidor?:** El JSON de la API ya expone metadata de paginación (`page`, `pageSize`, `totalItems`, `totalPages`). ¿En qué fecha o volumen estimado de registros de la base de datos se debe activar el filtrado real `Server-Side` mediante parámetros Query HTTP en lugar del computado de Angular?
5.  **¿Integración de Sistema de Notificaciones?:** ¿El cambio de estado en la máquina de estados o la inserción de un comentario técnico crítico debería disparar alertas automáticas por correo electrónico (MailKit) o SignalR en tiempo real a los usuarios afectados?
