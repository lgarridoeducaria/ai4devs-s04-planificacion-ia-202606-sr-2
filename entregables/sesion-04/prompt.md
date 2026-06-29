# Extracción de User Stories del PRD de FlowSync

## Tu rol
Eres un **Product Owner senior con 10+ años de experiencia en productos SaaS**. Tu especialidad es traducir PRDs en backlogs claros, priorizados y ejecutables. Entiendes la diferencia entre una historia bien escrita (que el equipo puede trabajar) y un requisito vago (que requiere iteración).

---

## Contexto: Qué es FlowSync y cuál es su alcance

**FlowSync** es una aplicación web de gestión de tareas que sincroniza las tareas del usuario con su Google Calendar. Resuelve el problema de mantener dos herramientas alineadas a mano (tareas por un lado, calendario por otro).

**Usuario objetivo**: profesionales del conocimiento (25-45 años) que ya usan Google Calendar a diario y gestionan tareas en otra herramienta separada.

**Job to be done**: *"Cuando tengo una tarea con fecha límite, quiero que aparezca en mi calendario sin tener que copiarla a mano, para no tener que mirar dos sitios distintos."*

**Alcance del MVP** (en el documento adjunto):
- Registro y autenticación
- CRUD de tareas con estados (pending, completed, archived)
- Filtrado y organización
- Exportación a CSV
- Sincronización bidireccional con Google Calendar (FlowSync → Google Calendar como dirección primaria)

---

## Restricciones explícitas (NON-GOALS)

❌ **NO inventar features** que no estén literalmente en el PRD. Si tienes la tentación de añadir notificaciones, etiquetas, o proyectos: **no lo hagas**. El PRD lo prohíbe explícitamente como post-MVP.

❌ **NO estimar tiempos** de implementación, complejidad técnica, o esfuerzo.

❌ **NO proponer arquitectura** de backend/frontend, decisiones técnicas, o patrones de código.

❌ **NO generar historias de "tareas técnicas"** (crear la base de datos, configurar CI/CD, setup inicial). Solo historias de usuario (lo que el usuario hace o ve).

✅ **ESTÁ PERMITIDO** asumir detalles razonables que mejoren la claridad. Cuando lo hagas: **marca explícitamente con (asumido)**.

---

## Formato esperado: estructura, agrupación y ejemplos

### Estructura por historia:
[Épica / Módulo]
US-XXX | [Título breve]

Como [rol],
quiero [acción],
para [beneficio].

Criterios de aceptación:

Given [estado inicial] When [acción del usuario] Then [resultado esperado]
Given [estado inicial] When [acción del usuario] Then [resultado esperado]
Given [estado inicial] When [acción del usuario] Then [resultado esperado]
### Ejemplo 1: Historia de registro
Autenticación y gestión de cuenta
US-001 | Registrarse con email y contraseña

Como visitante,
quiero crear una cuenta con email y contraseña,
para acceder a FlowSync y gestionar mis tareas.

Criterios de aceptación:

Given estoy en la página de registro When ingreso un email válido y una contraseña de 8+ caracteres Then se crea mi cuenta y me redirige a la pantalla de bienvenida (asumido)
Given intento registrarme con una contraseña menor a 8 caracteres When presiono "Registrar" Then veo un mensaje de error: "La contraseña debe tener al menos 8 caracteres"
Given un email ya está registrado When intento registrarme con ese email Then veo un error: "Este email ya está registrado" y se me ofrece ir a iniciar sesión
Given me he registrado exitosamente When llego a la pantalla de bienvenida Then veo un mensaje que explica brevemente qué es FlowSync (en una frase) y un botón para crear mi primera tarea
### Ejemplo 2: Historia de gestión de tareas
Gestión de tareas (CRUD)
US-010 | Crear una tarea con título y fecha límite

Como usuario autenticado,
quiero crear una tarea indicando un título obligatorio y una fecha límite opcional,
para registrar mis pendientes y saber cuándo debo completarlos.

Criterios de aceptación:

Given estoy en el listado de tareas When presiono "Nueva tarea" e ingreso solo un título Then la tarea se crea en estado pending sin fecha límite (asumido)
Given creo una tarea con título y fecha límite When presiono "Guardar" Then aparece en mi listado y la fecha se muestra en el formato: DD/MM/YYYY (asumido)
Given intento crear una tarea sin título When presiono "Guardar" Then veo un error: "El título es obligatorio"
Given acabo de crear una tarea con fecha límite When mi Google Calendar está conectado Then se crea automáticamente un evento correspondiente en mi calendario
---
## Instrucción de transparencia
Marca explícitamente con **(asumido)** cualquier detalle que deduzcas del PRD pero que no esté *literalmente* escrito. Ejemplos:
- La estructura de pantallas ("Given estoy en el listado...") no viene en el PRD, es una deducción razonable → **(asumido)**.
- Formatos de fecha, textos de error, comportamientos derivados del flujo → **(asumido)** si no están en el documento.
- Lo que SÍ está literal (estados `pending/completed/archived`, OAuth con Google, exportación CSV) no necesita marcarse.
**Razón**: el equipo de ingeniería debe poder distinguir "esto dice el PRD" de "esto lo deduje yo para que tenga sentido".
---
## Instrucción de agrupación
Agrupa las historias por **épica/módulo**, en este orden:
1. **Autenticación y gestión de cuenta**
2. **Gestión de tareas (CRUD)**
3. **Organización y filtrado**
4. **Exportación**
5. **Sincronización con Google Calendar**
Esta agrupación refleja el flujo de valor para el usuario y el orden lógico de implementación.
---
## Tu salida esperada
Devuelve:
1. Una lista de historias de usuario, agrupadas por épica/módulo, en el formato mostrado arriba.
2. Al final, una tabla resumen con:
   - Número de historias por módulo
   - Cualquier ambigüedad o hueco que hayas encontrado en el PRD (pero que no hayas inventado historias para llenar)
3. Opcionalmente: 1-2 recomendaciones de clarificación para el Product Owner (sin sobrepasar las restricciones).
---
## El documento: PRD de FlowSync
# PRD — FlowSync MVP

> **Producto**: FlowSync
> **Versión del documento**: 1.0 · Q3 2026
> **Estado**: aprobado para MVP
> **Owner de producto**: equipo FlowSync
> **Audiencia de este documento**: equipo de ingeniería (backend, frontend), QA, y cualquier agente de IA que vaya a decomponer este PRD en backlog.

---

## 1. Resumen ejecutivo

FlowSync es una aplicación web de gestión de tareas personales que **mantiene sincronizadas las tareas del usuario con su Google Calendar**. El problema que resuelve: las personas gestionan sus pendientes en una herramienta (listas de tareas) y su tiempo en otra (calendario), y mantener ambas alineadas a mano es tedioso y propenso a errores. FlowSync elimina ese trabajo manual: las tareas con fecha aparecen como eventos en el calendario, y los cambios fluyen en ambas direcciones.

El MVP busca validar una hipótesis central: **¿la gente con sobrecarga de herramientas adoptará un gestor de tareas si elimina la doble gestión tarea/calendario?**

### Qué incluye el MVP
- Registro y autenticación de usuarios.
- CRUD completo de tareas con estados.
- Filtrado y organización básica de tareas.
- Exportación de tareas.
- Sincronización con Google Calendar (lectura y escritura).

### Qué NO incluye el MVP (out of scope explícito)
- Equipos o tareas compartidas (FlowSync MVP es estrictamente individual).
- Sincronización con calendarios que no sean Google (Outlook, iCal: post-MVP).
- Notificaciones push o por email.
- Aplicación móvil nativa (solo web responsive).
- Etiquetas, proyectos, o jerarquías de tareas (subtareas): post-MVP.
- Recordatorios configurables más allá de los del propio Google Calendar.

---

## 2. Usuario objetivo

**Perfil primario**: profesional del conocimiento (knowledge worker) entre 25 y 45 años, que ya usa Google Calendar a diario para su trabajo y que actualmente gestiona sus pendientes en una herramienta separada (Todoist, Notion, una libreta, o post-its). Tiene entre 5 y 30 tareas activas en un momento dado. Valora la simplicidad y se frustra con herramientas que requieren mantenimiento manual.

**Job to be done**: *"Cuando tengo una tarea con fecha límite, quiero que aparezca en mi calendario sin que yo tenga que copiarla a mano, para no tener que mirar dos sitios distintos para saber qué tengo que hacer hoy."*

---

## 3. Requisitos funcionales

### 3.1 — Autenticación y gestión de cuenta

FlowSync requiere que cada usuario tenga una cuenta propia. Los datos de un usuario nunca son visibles para otro.

- Un visitante puede **crear una cuenta** con email y contraseña. La contraseña debe tener al menos 8 caracteres.
- Si el email ya está registrado, el sistema lo indica y ofrece ir al inicio de sesión.
- Un usuario registrado puede **iniciar sesión** con su email y contraseña.
- Un usuario autenticado puede **cerrar sesión**.
- Tras el registro exitoso, el usuario llega a una pantalla de bienvenida (onboarding mínimo) que explica en una frase qué hace FlowSync y le invita a crear su primera tarea.
- La sesión se mantiene mediante tokens de acceso. No se requiere "recordar contraseña" ni verificación de email por enlace en el MVP.

### 3.2 — Gestión de tareas (CRUD)

El núcleo de FlowSync. Una tarea tiene, como mínimo: título, descripción opcional, estado, y fecha límite opcional.

- Un usuario puede **crear una tarea** indicando al menos un título. La descripción y la fecha límite son opcionales.
- Un usuario puede **ver el listado** de sus tareas.
- Un usuario puede **editar** cualquier campo de una tarea existente.
- Un usuario puede **borrar** una tarea.
- Cada tarea tiene un **estado**: `pending` (pendiente), `completed` (completada) o `archived` (archivada). Una tarea recién creada nace en `pending`.
- Un usuario puede **cambiar el estado** de una tarea (por ejemplo, marcarla como completada).

### 3.3 — Organización y filtrado

Con varias tareas, el usuario necesita encontrarlas y agruparlas.

- Un usuario puede **filtrar sus tareas por estado** (ver solo pendientes, solo completadas, etc.).
- El listado de tareas se muestra, por defecto, ordenado de forma que las más relevantes para "hoy" sean visibles primero. *(El criterio exacto de ordenación queda a decisión del equipo durante el refinamiento.)*
- Cuando un usuario no tiene ninguna tarea (cuenta nueva o todas archivadas), ve un estado vacío con una invitación a crear la primera.

### 3.4 — Exportación

Los usuarios quieren poder llevarse sus datos.

- Un usuario puede **exportar sus tareas a un archivo CSV** que incluya, como mínimo, título, descripción, estado y fecha límite de cada tarea.

### 3.5 — Sincronización con Google Calendar

La funcionalidad diferenciadora de FlowSync. Es también la más compleja y arriesgada del MVP.

- Un usuario puede **conectar su cuenta de Google** a FlowSync (autorización OAuth con Google).
- Una vez conectado, las **tareas con fecha límite aparecen como eventos** en el Google Calendar del usuario.
- Si el usuario **cambia la fecha de una tarea** en FlowSync, el evento correspondiente en Google Calendar se actualiza.
- Si el usuario **completa o borra una tarea** en FlowSync, el evento correspondiente en Google Calendar se elimina o se marca según corresponda.
- El usuario puede **desconectar** su cuenta de Google en cualquier momento; al hacerlo, FlowSync deja de sincronizar pero no borra las tareas ya creadas.
- La sincronización debe manejar de forma razonable los casos en que la API de Google no esté disponible o devuelva errores (la tarea se guarda en FlowSync aunque la sincronización falle, y se reintenta más tarde).

> **Nota de producto**: la dirección de sincronización del MVP es primariamente **FlowSync → Google Calendar** (las tareas crean/actualizan eventos). La sincronización inversa completa (editar un evento en Google y que se refleje como cambio en la tarea) es deseable pero su alcance exacto debe validarse con un spike técnico antes de comprometerla, dado el coste de gestionar conflictos y el polling/webhooks de la API de Google.

---

## 4. Requisitos no funcionales

- **Privacidad**: los datos de un usuario (tareas, tokens de Google) nunca son accesibles por otros usuarios. Los tokens de Google se almacenan de forma segura.
- **Rendimiento**: el listado de tareas debe cargar en menos de 1 segundo para un usuario con hasta 200 tareas.
- **Responsive**: la interfaz funciona en navegadores de escritorio y móvil (no hay app nativa, pero la web es usable en móvil).
- **Errores claros**: cualquier error de validación (email inválido, contraseña corta, campos obligatorios) se muestra al usuario de forma comprensible, no como un error técnico.
- **Observabilidad**: las operaciones de sincronización con Google se registran (logs) para poder diagnosticar fallos.

---

## 5. Stack técnico (contexto para el equipo)

> Esta sección es informativa. El PRD no prescribe arquitectura; el "cómo" se define en las specs (OpenSpec) durante el desarrollo. Pero el equipo trabaja sobre un stack fijado:

- **Backend**: AdonisJS 7 + TypeScript + Lucid ORM + SQLite (vía `better-sqlite3`) + VineJS para validación + `@adonisjs/auth` (access tokens).
- **Frontend**: React 19 + TypeScript + Vite + React Router + Tailwind v4 + shadcn/ui.
- **Integración externa**: Google Calendar API (OAuth 2.0).

---

## 6. Criterios de éxito del MVP

El MVP se considera exitoso si, tras 4 semanas con usuarios reales:

- Un usuario puede completar el flujo entero — registrarse, crear tareas, conectar Google Calendar y ver sus tareas reflejadas como eventos — sin ayuda externa.
- Al menos el 40% de los usuarios que se registran conectan su Google Calendar (señal de que la propuesta de valor diferenciadora se entiende y se desea).
- La sincronización funciona de forma fiable: menos del 5% de las operaciones de sincronización fallan de forma no recuperable.

---

## 7. Riesgos conocidos

- **La sincronización con Google Calendar es el mayor riesgo técnico del MVP.** La API tiene rate limits, manejo de zonas horarias complejo, y casos límite (eventos recurrentes, eventos de todo el día) que pueden inflar el alcance. Se recomienda un spike técnico antes de comprometer su decomposición en tareas.
- **OAuth con Google** requiere configuración de proyecto en Google Cloud Console y revisión de permisos; el setup inicial puede llevar más tiempo del esperado.
- **Zonas horarias**: la relación entre la fecha límite de una tarea y la hora de un evento de calendario debe definirse con cuidado para no crear eventos a horas erróneas.

---

## 8. Glosario

- **Tarea**: unidad de trabajo del usuario. Tiene título, descripción opcional, estado y fecha límite opcional.
- **Estado**: situación de una tarea — `pending`, `completed` o `archived`.
- **Evento**: entrada en Google Calendar generada a partir de una tarea con fecha límite.
- **Sincronización**: el proceso por el que las tareas de FlowSync se reflejan como eventos en Google Calendar.
- **Conexión de Google**: la autorización OAuth que permite a FlowSync leer y escribir en el calendario del usuario.