# 🚀 PARTE A: Notas de Desarrollo y Guía Operacional (Angular 21)

Este archivo contiene la guía técnica de operación, la arquitectura final de componentes implementada y la hoja de ruta para futuras optimizaciones de rendimiento en la plataforma de tickets.

---

## 1. Cómo Correr el Proyecto (Entorno Local Windows 11)

Para levantar la aplicación de forma nativa en tu entorno de desarrollo, asegúrate de tener instalado [Node.js (versión LTS)](https://nodejs.org) y ejecuta la siguiente secuencia en tu terminal de PowerShell:

1. **Instalar Dependencias de Angular** (Situado en la raíz del proyecto):
   ```powershell
   npm install
   ```
2. **Instalar Librería de Detección de Cambios** (Requerida en Angular 21):
   ```powershell
   npm install zone.js
   ```
3. **Habilitar Ejecución de Scripts en Windows** (Si PowerShell bloquea los comandos `ng`):
   ```powershell
   Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
   ```
4. **Encender Servidor con Recarga en Vivo**:
   ```powershell
   ng serve -o
   ```
   * *La aplicación compilará en limpio y abrirá de forma automática la dirección `http://localhost:4200` en tu navegador web.*
   * *Nota: Asegúrate de tener encendido tu backend en `https://localhost:7070` con las políticas de CORS activas hacia el puerto 4200.*

---

## 2. Estructura Completa de Carpetas (Feature-Based Architecture)

El frontend está estructurado siguiendo un patrón modular basado en características independientes (*Features*), promoviendo el aislamiento de código y la mantenibilidad a gran escala:

```text
src/app/
├── core/                         # Singletons globales (Modelos e Interceptors)
│   ├── interceptors/
│   │   └── error.interceptor.ts  # Inyección global de cabeceras de auditoría y captura de 400/404/500
│   └── models/
│       └── ticket.model.ts       # Tipado estricto alineado con el JSON camelCase de .NET y SQL Server
├── features/                     # Módulos o dominios de negocio principales
│   └── tickets/
│       ├── pages/                # Componentes Standalone de vista (Páginas)
│       │   ├── ticket-detail/    # Vista de folio, línea de tiempo CSS y máquina de estados lineal
│       │   ├── ticket-form/      # Formulario reactivo con validaciones e inputs UX-friendly
│       │   └── ticket-list/      # Grilla responsiva con buscador e intersección de filtros con Signals
│       ├── services/
│       │   └── tickets.service.ts # Servicio de negocio y comunicación API con Signals de solo lectura
│       └── tickets.routes.ts     # Enrutamiento de sub-características cargado de forma perezosa
├── app.css                       # Estilos CSS globales y configuraciones de Bootstrap 5
├── app.html                      # Layout maestro con barra de navegación responsiva y contenedor dinámico
├── app.routes.ts                 # Rutas maestras protegidas con carga diferida (Lazy Loading)
└── app.ts                        # Configuración e inicio del componente raíz de la aplicación
```

---

## 3. Próximas Mejoras Recomendadas (Roadmap de Performance)

Para escalar este sistema a un entorno empresarial con alto tráfico y alta concurrencia, se sugieren las siguientes 3 optimizaciones estructurales:

### A. Estrategia de Caching de Estados (`State Preserving`)
*   **Propósito:** Evitar llamadas HTTP repetitivas innecesarias hacia el endpoint `api/tickets` cada vez que el operador navega entre la vista detallada y el listado principal.
*   **Implementación:** Modificar el método `loadTickets()` para evaluar si el Signal ya cuenta con registros almacenados localmente antes de disparar la petición web (`if (this.#tickets().length > 0) return;`), sirviendo los datos en memoria de forma instantánea.

### B. Actualizaciones Optimistas (`Optimistic Updates`)
*   **Propósito:** Eliminar la percepción de latencia de red (bloqueos por spinner de carga) al interactuar con flujos interactivos comunes como cambiar el estado del ticket o enviar un comentario técnico.
*   **Implementación:** Configurar el método `changeStatus()` para pintar el cambio de estado en la UI de inmediato asumiendo el éxito en el servidor, revirtiendo la señal atómicamente a su valor original solo en caso de capturar una excepción HTTP `500` o `400` del backend.

### C. Paginación Real Server-Side
*   **Propósito:** Evitar la degradación del rendimiento (*performance*) del navegador cuando la tabla `[dbo].[Ticket]` supere las decenas de miles de registros históricos.
*   **Implementación:** Rediseñar la comunicación inyectando parámetros Query (`?page=1&pageSize=10`) para que SQL Server filtre mediante sentencias `OFFSET FETCH` nativas, vinculando el pie de la tabla con la metadata `totalPages` y `page` provista por tu API.
