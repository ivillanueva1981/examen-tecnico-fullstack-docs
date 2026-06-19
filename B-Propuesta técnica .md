# 🗺️ PARTE B: Propuesta Técnica y Requerimientos del Sistema

Este documento define las especificaciones funcionales, los requisitos de calidad de software, el mapa de componentes y las estrategias de persistencia e integración corporativa del sistema.

---

## 1. Requerimientos Funcionales (RF)

*   **RF-01 (Listado de Incidentes):** El sistema debe desplegar de forma responsiva (Cards en móvil y Tabla en escritorio) las incidencias técnicas leyendo la propiedad `.items` del JSON de la API.
*   **RF-02 (Filtros en Tiempo Real):** El usuario debe poder realizar búsquedas por texto libre y filtrar simultáneamente por los catálogos en español provistos por el backend: Estado (`Abierto`, `EnProgreso`, `Cerrado`) y Prioridad (`Baja`, `Media`, `Alta`).
*   **RF-03 (Exhibición de Folio):** Cada registro listado debe mostrar visualmente el número de ticket único mediante la etiqueta destacada `Ticket #{id}`.
*   **RF-04 (Formulario con Validación):** La pantalla de registro debe validar de forma reactiva en el cliente que el Título tenga entre 5 y 120 caracteres, y la Descripción entre 15 y 2000 caracteres, bloqueando el guardado si las reglas fallan.
*   **RF-05 (Máquina de Estados Estricta):** Al gestionar un ticket, el sistema debe evaluar su estado y permitir avanzar exclusivamente bajo el flujo lineal: `Abierto` ➔ `EnProgreso` ➔ `Cerrado` mediante peticiones HTTP `PATCH` enviando el JSON `{"Status": "[Estado]"}`.
*   **RF-06 (Bitácora de Solución):** La vista detallada debe listar el historial cronológico de la tabla `[dbo].[Comment]` y permitir agregar una nueva nota mediante un `POST` enviando únicamente el cuerpo minimalista `{"text": "[Contenido]"}`.

---

## 2. Requerimientos No Funcionales (RNF)

*   **RNF-01 (Estado con Signals):** El control de estados locales y de carga debe resolverse mediante **Angular Signals**, garantizando sincronizaciones atómicas en la UI sin ciclos pesados de cambio.
*   **RNF-02 (Auditoría Inyectada):** Las llamadas HTTP de Angular deben interceptarse de forma global para adjuntar obligatoriamente las cabeceras de identidad de red: `X-User` (Nombre del operador) y `X-User-Id` (ID numérico).
*   **RNF-03 (Manejo Semántico de Errores):** El interceptor debe capturar fallas del servidor y desplegar alertas contextuales amigables para códigos `400` (Mal formato), `401/403` (Falta de acceso), `404` (Inexistente) y `500` (Caída de API).
*   **RNF-04 (Diseño Adaptable):** Toda la maquetación visual debe responder a principios de diseño fluido (*Mobile-First*) utilizando las utilidades de **Bootstrap 5**.
*   **RNF-05 (Carga Diferida):** La sub-ruta de tickets debe configurarse mediante `loadChildren` para no penalizar el tamaño ni tiempo de carga del paquete de inicio de la aplicación.

---

## 3. Supuestos del Sistema

1.  **Auditoría Estática Local:** Se asume que el sistema opera temporalmente con un operador inyectado en código dentro del interceptor para satisfacer las restricciones `NOT NULL` de la base de datos hasta acoplar un login con tokens JWT reales.
2.  **Consistencia de Estados:** Se asume que las columnas `Status` y `Priority` de SQL Server guardan strings planos en español idénticos a los catálogos parametrizados en la interfaz de Angular.
3.  **Filtrado en Memoria:** Se asume que para esta fase inicial el volumen total de tickets permite realizar búsquedas instantáneas combinadas mediante un operador `computed` de Angular sobre el listado en caché local.
4.  **Certificado de Confianza Local:** Se asume que los equipos de desarrollo cuentan con los certificados de confianza local de .NET configurados (`dotnet dev-certs https --trust`) para habilitar llamadas seguras HTTPS sin bloqueos del navegador.

---

## 4. Preguntas Abiertas e Incógnitas de Negocio

1.  **Vínculo con Tabla Product:** El script SQL Server expone la tabla `[dbo].[Product]`. ¿Los tickets de soporte deberán asociarse obligatoriamente a un producto o software del catálogo corporativo en futuras pantallas?
2.  **Flujos de Reapertura:** Una vez que un incidente transita a su estado final de `Cerrado`, ¿existirá algún rol supervisor o técnico senior capaz de reabrir el caso o el cierre es definitivo e inmutable?
3.  **Gestión de Archivos Adjuntos:** ¿Se requerirá que los técnicos adjunten capturas de pantalla, imágenes o documentos (tipo BLOB o Base64) tanto al registrar el ticket como al emitir una nota en la bitácora de comentarios?
4.  **Paginación del Servidor:** El JSON de la API expone metadata de paginación (`page`, `pageSize`, `totalItems`). ¿En qué volumen estimado de datos de la base de datos se debe migrar del filtro computado del frontend a un filtrado real en el servidor por parámetros query?
5.  **Sistema de Notificaciones Alerta:** ¿El cambio de estado en la máquina de estados o la inserción de un comentario técnico crítico debería disparar alertas por correo electrónico o SignalR en tiempo real a los usuarios afectados?

---

## 5. Arquitectura de Alto Nivel y Capas del Sistema

El sistema adopta una **Topología Desacoplada Basada en Servicios REST Stateless**, protegiendo el acceso a los datos y aislando la capa de presentación del motor relacional.

```text
[ Cliente Angular 21 ] ──( HTTPS + Headers Aud. )──> [ API Gateway / Reverso ]
                                                             │ (Ruteo Seguro)
                                                             ▼
                                                    [ Backend .NET Core API ]
                                                             │ (Dapper / EF Core)
                                                             ▼
                                                    [ SQL Server Base Datos ]
```

*   **Capa Frontend (Angular 21):** Cliente ligero standalone. Orquesta las vistas responsivas, ejecuta validaciones inmediatas en los formularios y centraliza el estado reactivo inmutable mediante Signals.
*   **Capa API (.NET Core C#):** Expone controladores limpios (`TicketsController.cs`). Recibe objetos JSON, extrae cabeceras de contexto web (`X-User`), valida las reglas de la máquina de estados y despacha códigos HTTP semánticos.
*   **Capa de Datos (SQL Server):** Almacena y procesa el esquema relacional `[soporte]`. Utiliza relaciones estrictas mediante llaves foráneas (`FK_Comment_Ticket`) para resguardar la integridad y consistencia relacional (ACID).

---

## 6. Estrategia de Persistencia, Auditoría e Integración Legada (API Gateway)

*   **Persistencia y Auditoría Pasiva:** Para evitar triggers costosos en la base de datos, la auditoría se resuelve en la capa de software. El interceptor de Angular inyecta automáticamente las cabeceras `X-User` y `X-User-Id`. La API de .NET captura estos valores del contexto HTTP y los inserta en las columnas `createdBy` y `createdAt`. SQL Server genera las llaves autoincrementales mediante `IDENTITY(1,1)`.
*   **Integración con Sistema Legado:** Se incorpora un componente **API Gateway** (ej. Ocelot, YARP o Nginx) como reverso proxy para unificar los dominios. Este ruteo dinámicamente el tráfico (`/api/tickets/*` hacia el nuevo desarrollo y `/api/inventario/*` hacia el sistema antiguo) y realiza transformaciones de cabeceras en vuelo si el software legado no admite el esquema de auditoría moderno.
