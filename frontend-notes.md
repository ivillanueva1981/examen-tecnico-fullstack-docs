# 📝 Notas de Desarrollo - Frontend (Angular 21)

Este documento contiene la guía técnica de operación, la arquitectura final implementada y la hoja de ruta para futuras iteraciones del sistema de gestión de tickets de soporte conectado a la base de datos `[soporte]` mediante API REST de .NET C#.

---

## 🚀 1. Cómo Correr el Proyecto

Para levantar el entorno de desarrollo local en equipos con **Windows 11**, asegúrate de tener instalado [Node.js (versión LTS)](https://nodejs.org) y sigue estos comandos secuenciales en la terminal integrada de VS Code:

1. **Instalar Dependencias** (en la raíz del proyecto):
   ```powershell
   npm install
   ```
2. **Habilitar ejecución de scripts en Windows** (si PowerShell bloquea el CLI de Angular):
   ```powershell
   Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
   ```
3. **Levantar Servidor de Desarrollo**:
   ```powershell
   ng serve -o
   ```
   * *La aplicación se compilará y abrirá de forma automática en el navegador web bajo la dirección estándar `http://localhost:4200`.*
   * *Nota: Asegúrate de tener encendido tu backend en `https://localhost:7070` con las políticas de CORS activas hacia el puerto 4200.*

---

## 📁 2. Estructura de Carpetas (Feature-Based Architecture)

El software fue diseñado bajo una arquitectura limpia orientada a características independientes (*Features*), promoviendo la modularidad y facilitando el escalado ininterrumpido del sistema:

```text
src/app/
├── core/                         # Singletons globales (Modelos, Interceptors)
│   ├── interceptors/
│   │   └── error.interceptor.ts  # Inyección global de headers (X-User) y captura de 400/401/404/500
│   └── models/
│       └── ticket.model.ts       # Tipado estricto alineado al JSON camelCase y base de datos SQL
├── features/                     # Módulos o características principales de negocio
│   └── tickets/
│       ├── pages/                # Componentes Standalone de vista (Rutas)
│       │   ├── ticket-detail/    # Detalle con Máquina de Estados C# y Línea de Tiempo
│       │   ├── ticket-form/      # Formulario reactivo de inserción protegido con validaciones UX
│       │   └── ticket-list/      # Grilla con filtros reactivos computados y buscador en caliente
│       ├── services/
│       │   └── tickets.service.ts # Servicio central de negocio con manejo de estado nativo mediante Signals
│       └── tickets.routes.ts     # Enrutamiento secundario de la característica
├── app.css                       # Estilos globales y reseteo base de Bootstrap 5
├── app.html                      # Layout principal con Navbar responsivo y <router-outlet>
├── app.routes.ts                 # Rutas maestras protegidas con Carga Perezosa (Lazy Loading)
└── app.ts                        # Configuración del componente raíz standalone
```

---

## ⚡ 3. Hoja de Ruta: 3 Mejoras Futuras Recomendadas

Para elevar este sistema a un entorno empresarial de alta disponibilidad y gran volumen de datos, se sugieren las siguientes optimizaciones de arquitectura:

### A. Estrategia de Caching de Datos (`State Preserving / HTTP Cache`)
* **Propósito**: Evitar peticiones HTTP repetitivas hacia el endpoint `api/tickets` cada vez que el operador va al detalle y regresa al listado principal.
* **Implementación**: Aprovechar la persistencia de los **Signals** en el servicio. Al invocar `loadTickets()`, validar primero si el Signal interno ya cuenta con datos cargados (`this.#tickets().length > 0`). Si ya existen, se sirve la información de memoria instantáneamente en lugar de disparar el `http.get`, añadiendo opcionalmente un botón manual de *"Sincronizar"* para refrescar a demanda.

### B. Actualizaciones Optimistas (`Optimistic Updates`)
* **Propósito**: Eliminar la percepción de latencia de red (el spinner de carga) al interactuar con flujos comunes como cambiar el estado del ticket o enviar un comentario técnico.
* **Implementación**: Al invocar `updateTicketStatus`, modificar inmediatamente el Signal `#tickets` en el frontend asumiendo que la transacción en la base de datos SQL Server será exitosa. El operador verá el cambio reflejado de forma instantánea. Si el servidor responde con un error inesperado (ej. código `500`), el bloque `.catch()` o el `.subscribe({ error })` revertirá atómicamente el estado local a su valor original emitiendo una notificación visual.

### C. Paginación y Filtrado Real del Lado del Servidor (`Server-Side Pagination`)
* **Propósito**: Evitar la degradación del rendimiento (*performance*) del navegador cuando la tabla `[dbo].[Ticket]` supere las decenas de miles de registros.
* **Implementación**: Modificar el `computed` local y rediseñar el servicio para pasar parámetros de consulta URL a .NET (ej. `api/tickets?page=1&pageSize=10&status=EnProgreso`). El backend procesará los filtros mediante comandos `OFFSET / FETCH NEXT` nativos en SQL Server. Se inyectarán botones de paginación numéricos en el pie de `ticket-list.html` aprovechando los campos numéricos reales `page` y `totalPages` provistos actualmente por la metadata de tu JSON.
