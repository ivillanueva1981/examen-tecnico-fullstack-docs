# Decisiones de Diseño de Backend y Trade-offs — API de Soporte

Este documento resume las decisiones técnicas clave tomadas durante el desarrollo de la API REST en .NET 8, junto con sus justificaciones y los trade-offs aceptados para equilibrar mantenibilidad, rendimiento y seguridad.

### 📌 Decisiones Arquitectónicas y Técnicas

*   **Arquitectura en 4 Capas Desacopladas (Separación de Responsabilidades):**
    *   **Decisión:** Se estructuró la solución en cuatro proyectos independientes: `WebApi` (Presentación), `Business` (Aplicación/Lógica), `DataAccess` (Infraestructura/Persistencia) y `Domain` (Core Puro).
    *   **Trade-off:** Incrementa la cantidad de archivos iniciales y requiere configuraciones explícitas de dependencias en un solo sentido (`WebApi` ➡️ `Business` ➡️ `Domain`). A cambio, se obtiene un código altamente testeable, mantenible y modular, impidiendo el acoplamiento directo de la base de datos con los controladores.

*   **Enfoque Database-First adaptado con Fluent API:**
    *   **Decisión:** Las entidades de `Domain` y el contexto de `DataAccess` se acoplaron de forma estricta a un script físico de SQL Server existente (`USE [soporte]`). Se utilizó Fluent API en lugar de Data Annotations en las entidades para no contaminar el dominio con metadatos del proveedor de base de datos.
    *   **Trade-off:** Exige un esfuerzo manual para replicar cambios del esquema de base de datos si el script se modifica, y requiere gestionar manualmente los IDs no autonuméricos (como en `Comment` y `Product`). Sin embargo, garantiza compatibilidad absoluta con bases de datos heredadas y optimiza el rendimiento del motor relacional.

*   **Aislamiento Total de Contratos mediante DTOs Específicos:**
    *   **Decisión:** Se prohibió la exposición directa de las entidades de dominio en los controladores. Se crearon DTOs específicos para cada operación (`CreateDto`, `UpdateDto`, `StatusUpdateDto`, `ResponseDto`).
    *   **Trade-off:** Duplica la declaración de propiedades similares entre clases y añade la necesidad de una capa de mapeo (gestionada eficientemente con **Mapster**). A cambio, mitiga por completo la vulnerabilidad de **Overposting**, protegiendo campos sensibles de auditoría (`CreatedBy`, `CreatedAt`) de modificaciones maliciosas por parte del cliente.

*   **Validación Desacoplada y Sanitización Estricta (FluentValidation):**
    *   **Decisión:** Se implementó **FluentValidation** en la capa de negocio para aislar las reglas de los contratos, incorporando una validación basada en expresiones regulares para detectar y bloquear cadenas con etiquetas HTML o scripts.
    *   **Trade-off:** Añade procesamiento de strings en memoria para cada petición de escritura (`POST`/`PUT`). Sin embargo, centraliza la lógica de validación y blinda el backend contra ataques de inyección de código como **Cross-Site Scripting (XSS)** antes de que los datos toquen SQL Server.

*   **Eager Loading en Consultas Jerárquicas:**
    *   **Decisión:** Se configuró el método `.Include(t => t.Comments)` de Entity Framework Core de forma explícita en el método `GetByIdAsync` del servicio de tickets.
    *   **Trade-off:** Incrementa el tamaño del payload JSON devuelto al cliente y genera consultas con `JOIN` en el servidor SQL Server. Se seleccionó este enfoque sobre *Lazy Loading* para optimizar el rendimiento web (evitando el problema de consultas N+1) y permitir que el Front-end (Angular) renderice la vista completa del ticket en una única petición HTTP.

*   **Manejo Global de Excepciones y Respuestas Consistentes:**
    *   **Decisión:** Se desarrolló un `ExceptionMiddleware` personalizado para interceptar cualquier excepción no controlada en la aplicación, mapeando errores específicos a códigos HTTP estándar (`400` Validación, `404` No Encontrado, `409` Conflicto, `500` Interno).
    *   **Trade-off:** Elimina el uso tradicional de bloques `try-catch` locales en los controladores, concentrando la lógica de captura en un solo punto del pipeline. Esto asegura que el cliente reciba siempre un formato JSON idéntico y estructurado (`ErrorResponse`), facilitando la gestión de errores en aplicaciones cliente.

*   **Logging Estratégico y Estructurado con Serilog:**
    *   **Decisión:** Se sustituyó el proveedor de logs por defecto por **Serilog**, configurando la escritura en archivos rotativos diarios en formato JSON indexable y enriqueciendo los eventos con datos de contexto de las operaciones críticas.
    *   **Trade-off:** Requiere configurar sinks y formateadores adicionales en el arranque (`Program.cs`). La ventaja crítica es que permite a herramientas de análisis (Elasticsearch, Seq) buscar y filtrar errores por propiedades de objetos (como `TicketId` o `UserId`) en lugar de analizar texto plano.

*   **Esquema de Autenticación Stub para Entorno de Desarrollo:**
    *   **Decisión:** Se implementó un middleware y un handler personalizados (`StubAuthHandler`) para interceptar las cabeceras `X-User` y `X-User-Id`, inyectando un `ClaimsPrincipal` simulado en las peticiones que cuenten con el atributo `[Authorize]`.
    *   **Trade-off:** No debe utilizarse bajo ningún motivo en entornos de producción, ya que carece de firmas criptográficas. No obstante, acelera drásticamente la etapa de desarrollo y pruebas en Postman o Angular, permitiendo validar las reglas de auditoría y autorizaciones nativas de .NET sin la fricción de generar tokens JWT constantemente.
