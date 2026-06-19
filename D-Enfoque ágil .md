# 📅 PARTE D: Enfoque Ágil y Planificación del Sprint

Este apartado define el marco metodológico Scrum para la ejecución, estimación relativa y mitigación de riesgos del proyecto en un ciclo cerrado de desarrollo.

---

## 1. Sprint Backlog: Sprint 1 (Duración: 2 Semanas)

El objetivo de este Sprint es poner en producción el núcleo del sistema (*Core MVP*) que habilite la persistencia y el ciclo de vida básico de las incidencias técnicas de soporte.

| ID | Historia de Usuario (User Story) | Estimación (Story Points) |
| :--- | :--- | :---: |
| **US-01** | **Como** operador técnico, **quiero** visualizar un panel con todos los incidentes de soporte **para** conocer el estado actual de la plataforma de forma inmediata. | **5 SP (M)** |
| **US-02** | **Como** analista de mesa de ayuda, **quiero** filtrar los tickets por estado y prioridad **para** enfocar mis esfuerzos en las fallas críticas de la base de datos. | **3 SP (S)** |
| **US-03** | **Como** desarrollador, **quiero** buscar tickets mediante texto libre en el asunto o descripción **para** encontrar soluciones a incidencias similares registradas previamente. | **3 SP (S)** |
| **US-04** | **Como** operador de soporte, **quiero** ver de forma destacada el folio único `#id` de cada tarjeta **para** agilizar la comunicación interna e identificar los casos. | **1 SP (XS)** |
| **US-05** | **Como** usuario afectado, **quiero** un formulario con validación inmediata de caracteres **para** registrar incidencias con información descriptiva útil para los técnicos. | **5 SP (M)** |
| **US-06** | **Como** técnico especialista, **quiero** acceder a la vista detallada de una incidencia **para** analizar minuciosamente la descripción técnica extendida del problema. | **3 SP (S)** |
| **US-07** | **Como** ingeniero de soporte, **quiero** hacer avanzar secuencialmente el estado del ticket (`Abierto` ➔ `EnProgreso` ➔ `Cerrado`) **para** reflejar el progreso del flujo de trabajo real. | **8 SP (L)** |
| **US-08** | **Como** administrador del sistema, **quiero** agregar comentarios técnicos en una línea de tiempo dentro del ticket **para** documentar la bitácora y la solución aplicada. | **5 SP (M)** |
| **US-09** | **Como** líder técnico, **quiero** interceptar de forma transparente las cabeceras `X-User` y `X-User-Id` en las peticiones HTTP **para** auditar los registros en SQL Server sin forzar el inicio de sesión. | **5 SP (M)** |
| **US-10** | **Como** usuario del sistema, **quiero** que la interfaz de usuario se adapte fluidamente a mi teléfono móvil **para** poder gestionar incidencias críticas desde cualquier lugar. | **5 SP (M)** |

---

## 2. Criterios de Aceptación Detallados (Definition of Done)

### 📝 Criterios para US-05: Formulario de Registro de Incidencias
*   **Escenario 1: Validación de campos obligatorios vacíos**
    *   **Dado** que el usuario se encuentra en la pantalla de creación de tickets `/tickets/new`.
    *   **Cuando** intenta presionar el botón "Guardar en Base de Datos" sin rellenar los inputs.
    *   **Entonces** el botón debe permanecer deshabilitado y los campos obligatorios deben marcarse con bordes rojos y alertas visuales UX indicando que son requeridos.
*   **Escenario 2: Restricción de longitud mínima en el Asunto**
    *   **Dado** que el usuario escribe un texto en el campo Título.
    *   **Cuando** el texto introducido tiene menos de 5 caracteres y el usuario cambia de foco (*blur*).
    *   **Entonces** el formulario reactivo de Angular debe disparar la clase `is-invalid` de Bootstrap y mostrar el mensaje: *"El asunto debe ser más descriptivo (mínimo 5 letras)."*
*   **Escenario 3: Envío exitoso de datos a la API REST**
    *   **Dado** que el formulario es válido y el usuario presiona "Guardar en Base de Datos".
    *   **Cuando** la API responde con un estado de éxito `201 Created`.
    *   **Entonces** la aplicación debe limpiar el estado del formulario, añadir el registro al listado inmutable mediante Signals y redirigir automáticamente al operador a la ruta `/tickets`.

### 📝 Criterios para US-07: Cambio de Estado Secuencial (Máquina de Estados)
*   **Escenario 1: Renderizado condicional de acciones según el flujo**
    *   **Dado** que un ticket se encuentra guardado en la base de datos con el estado plano `Abierto`.
    *   **Cuando** el ingeniero de soporte ingresa a la vista de detalle `/tickets/:id`.
    *   **Entonces** la columna derecha de acciones debe renderizar exclusivamente el botón dinámico: **`Mover a: EnProgreso ➔`**.
*   **Escenario 2: Actualización de estado en el backend e interfaz**
    *   **Dado** que el técnico presiona el botón para avanzar el flujo.
    *   **Cuando** Angular despacha la petición HTTP `PATCH` con el JSON `{"Status": "EnProgreso"}` y el servidor responde con éxito.
    *   **Entonces** el Signal de la vista debe mutar atómicamente, refrescar el distintivo visual (*badge*) de la pantalla a color azul y cambiar el botón de acción de forma inmediata a **`Mover a: Cerrado ➔`**.
*   **Escenario 3: Bloqueo de transiciones en estado terminal**
    *   **Dado** que el ticket ha alcanzado el estado de `Cerrado`.
    *   **Cuando** se carga la pantalla de detalle.
    *   **Entonces** el bucle `@for` de transiciones debe quedar en estado `@empty`, inhabilitando cualquier botón de escritura y desplegando el cartel informativo de registro bloqueado y archivado.

---

## 3. Matriz de Riesgos y Planes de Mitigación

1.  **Riesgo de Bloqueo por CORS (Cross-Origin Resource Sharing):**
    *   *Descripción:* Que los navegadores web de los desarrolladores aborten las peticiones HTTP (`Error 0`) debido a que la API de .NET en el puerto 7070 rechaza las solicitudes provenientes del dominio local de Angular en el puerto 4200.
    *   *Mitigación:* Configurar e inyectar de forma prioritaria en el archivo `Program.cs` de C# la política de orígenes permitidos `app.UseCors("PermitirAngular")` antes de comenzar a lanzar el frontend.
2.  **Riesgo de Respuestas Nulas de C# en Métodos de Escritura (Null Reference Exceptions):**
    *   *Descripción:* Que la API REST de .NET devuelva códigos vacíos `204 No Content` al cambiar de estado, provocando que Angular reviente en consola al intentar mapear objetos inexistentes (`Cannot read properties of null`).
    *   *Mitigación:* Diseñar el servicio `tickets.service.ts` desacoplado de la respuesta del body de la API, actualizando los Signals internos utilizando estrictamente el valor del parámetro local enviado por el usuario tras capturar la confirmación del servidor.
3.  **Riesgo de Inconsistencia de Datos por Nomenclatura (Case Sensitivity):**
    *   *Descripción:* Que los datos se guarden en la base de datos SQL Server bajo formato `PascalCase` y .NET los serialice en `camelCase`, causando que las tarjetas de Angular se muestren vacías por incompatibilidad de variables.
    *   *Mitigación:* Establecer desde el día uno un contrato de interfaces TypeScript estricto en `ticket.model.ts` con propiedades en minúsculas y mapear el payload saliente de los formularios en concordancia exacta.
