# 📊 Análisis de Rendimiento de Base de Datos (SQL Server)
## Sistema de Gestión de Tickets de Soporte - Esquema `[soporte]`

Este documento contiene la propuesta de optimización, estrategias de diagnóstico y el análisis de casos de negocio para el modelo relacional compuesto por las tablas `[Ticket]`, `[Comment]` y `[User]`.

---

## 🚀 1. Propuesta de Índices No Agrupados (Non-Clustered Indexes)

Para mitigar el impacto de las consultas recurrentes y asegurar respuestas en milisegundos a medida que el volumen de datos escale, se proponen los siguientes dos índices:

### Índice 01: Optimización de Búsquedas y Filtros en el Listado Central
```sql
CREATE NONCLUSTERED INDEX IX_Ticket_Status_Priority_CreatedAt
ON [dbo].[Ticket] ([Status], [Priority], [CreatedAt])
INCLUDE ([Title], [Description], [CreatedBy]);
```
*   **¿Por qué? (Justificación):** Tu pantalla principal (`ticket-list`) ejecuta constantemente intersecciones de filtros basados en `Status` y `Priority`, ordenando los resultados de forma descendente por `CreatedAt`. Al definir estas tres columnas como llaves del índice, SQL Server realiza un **Index Seek** directo y ordenado en memoria. La cláusula `INCLUDE` añade los campos complementarios necesarios para el JSON de la API, evitando que el motor de base de datos tenga que ir a buscar los textos al disco duro mediante un costoso *Key Lookup*.

### Índice 02: Cobertura e Integridad de la Llave Foránea de Comentarios
```sql
CREATE NONCLUSTERED INDEX IX_Comment_TicketId_CreatedAt
ON [dbo].[Comment] ([TicketId], [CreatedAt])
INCLUDE ([Text], [CreatedBy]);
```
*   **¿Por qué? (Justificación):** Cada vez que un operador abre el detalle de una incidencia (`ticket-detail`), la API ejecuta una consulta relacional filtrando por `TicketId` para renderizar el historial de seguimiento. Por defecto, SQL Server **no indexa automáticamente las llaves foráneas (FK)**. Sin este índice, consultar los comentarios de un único ticket obligará al motor a realizar un escaneo completo (*Table Scan*) de la tabla `[Comment]`, degradando severamente el performance cuando la bitácora técnica alcance cientos de miles de registros.

---

## 🛠️ 2. Metodología de Validación de Mejoras (Diagnóstico)

Para comprobar de forma cuantitativa que los índices propuestos reducen el consumo de recursos en Windows 11, se utilizarán las siguientes tres herramientas nativas de SQL Server Management Studio (SSMS):

1.  **Estadísticas de Tiempo y Entrada/Salida (I/O):**
    Antes de ejecutar las consultas de prueba, se activan los contadores en la sesión mediante:
    ```sql
    SET STATISTICS IO ON;
    SET STATISTICS TIME ON;
    ```
    *   **Validación:** Analizaremos las lecturas lógicas (*logical reads*). Un decremento drástico en las lecturas lógicas (por ejemplo, pasar de 5000 a 12 páginas leídas en memoria) confirmará que el índice aisló los registros de manera eficiente.
2.  **Plan de Ejecución Gráfico (Actual Execution Plan):**
    Presionando `Ctrl + M` en SSMS antes de ejecutar la consulta, analizaremos el árbol de operadores.
    *   **Validación:** Validaremos el cambio del operador **`Table Scan`** o **`Index Scan`** (lectura secuencial pesada) por un operador **`Index Seek`** (búsqueda directa por puntero). Así mismo, nos cercioraremos de que el costo estimado del plan disminuya y desaparezca cualquier advertencia de *Missing Index* en color verde.
3.  **Monitoreo de Estadísticas de Distribución:**
    SQL Server utiliza las estadísticas para decidir si usa o no un índice. Validaremos la vigencia y salud de las muestras mediante:
    ```sql
    DBCC SHOW_STATISTICS ('dbo.Ticket', 'IX_Ticket_Status_Priority_CreatedAt');
    ```
    *   **Validación:** Esto asegura que la densidad y el histograma de datos estén actualizados, permitiendo que el optimizador de C# y SQL Server tome siempre la ruta de ejecución más rápida en producción.

---

## ⚠️ 3. Identificación de Antipatrones de Rendimiento

Analizando las consultas habituales de desarrollo, se identificó un **Antipatrón Crítico de No-Sargabilidad (Non-Sargable Query)** al buscar tickets atrasados:

*   **El código con el antipatrón:**
    ```sql
    -- ANTIPATRÓN: Obliga al motor a calcular la función fila por fila
    SELECT Id, Title FROM [dbo].[Ticket]
    WHERE DATEDIFF(day, CreatedAt, GETDATE()) > @DaysThreshold AND Status <> 'Cerrado';
    ```
*   **¿Por qué es un error técnico?:** Al envolver la columna `CreatedAt` dentro de la función `DATEDIFF`, SQL Server se ve imposibilitado de predecir la posición de los datos. Esto **anula por completo el uso de cualquier índice** en dicha columna, forzando un *Table Scan* completo en producción.
*   **La solución optimizada (Sargable):**
    ```sql
    -- SOLUCIÓN: El cálculo se realiza del lado del parámetro estático
    SELECT Id, Title FROM [dbo].[Ticket]
    WHERE CreatedAt < DATEADD(day, -@DaysThreshold, GETDATE()) AND Status <> 'Cerrado';
    ```
    Al despejar la columna y pasar la matemática al parámetro (`DATEADD`), el optimizador calcula la fecha límite **una sola vez** al inicio y ejecuta un *Index Seek* ultra veloz sobre las filas afectadas.

---

## 💼 4. Caso de Análisis de Arquitectura y Negocio

### Escenario de Negocio:
La compañía experimenta un crecimiento agresivo en su mesa de ayuda, alcanzando un histórico de **2 millones de tickets** y **8 millones de comentarios**. Los coordinadores reportan que el panel de control de Angular tarda más de 8 segundos en cargar, y la base de datos SQL Server sufre de picos de 100% de uso de CPU. Tras auditar los logs de la API en .NET, se descubre que el backend está ejecutando un mapeo ineficiente (`SELECT *`) que une las tablas mediante agrupaciones pesadas.

### Decisiones de Arquitectura e Ingeniería Aplicadas:

1.  **Refactorización del Endpoint a DTOs Estrictos:**
    Se eliminó el uso de `SELECT *` en el repositorio. Se diseñó un Data Transfer Object (DTO) optimizado que solicita exclusivamente las 6 columnas requeridas por las tarjetas del frontend. Esto redujo drásticamente el uso de memoria RAM en el servidor de aplicaciones .NET y disminuyó el peso del payload JSON transferido por la red de Windows 11.
2.  **Implementación de un Índice Filtrado Especializado:**
    Sabiendo que el negocio dicta que el **92% de los 2 millones de tickets históricos ya se encuentran en estado 'Cerrado'**, las búsquedas del listado de soporte solo se concentran en el 8% de incidentes activos. Se decidió crear un **Índice No Agrupado Filtrado**:
    ```sql
    CREATE NONCLUSTERED INDEX IX_Ticket_Solo_Activos
    ON [dbo].[Ticket] ([CreatedAt])
    INCLUDE ([Title], [Priority], [CreatedBy])
    WHERE [Status] <> 'Cerrado'; -- CONDICIÓN FILTRADA
    ```
    *   **Resultado de impacto:** El tamaño físico del índice se redujo en un 90% en el disco del servidor SQL Server, permitiendo que quepa por completo en la memoria caché e incrementando la velocidad de las búsquedas y ordenamientos en más de un **600%**.
