📋 User Stories - FlowSync MVP
1. Autenticación y gestión de cuenta
US-001 | Registrarse con email y contraseña
Como visitante,
quiero crear una cuenta con email y contraseña,
para acceder a FlowSync y gestionar mis tareas.

Criterios de aceptación:

Given estoy en la página de registro When ingreso un email válido y una contraseña con 8 o más caracteres Then se crea mi cuenta y me redirige a la pantalla de bienvenida (asumido)
Given intento registrarme con una contraseña menor a 8 caracteres When presiono "Registrar" Then veo un mensaje de error: "La contraseña debe tener al menos 8 caracteres"
Given un email ya está registrado When intento registrarme con ese email Then veo un error: "Este email ya está registrado" y se me ofrece un enlace para iniciar sesión
Given me he registrado exitosamente When llego a la pantalla de bienvenida Then veo un mensaje que explica brevemente qué es FlowSync (en una frase) y un botón para crear mi primera tarea
US-002 | Iniciar sesión con email y contraseña
Como usuario registrado,
quiero iniciar sesión con mi email y contraseña,
para acceder a mi cuenta y mis tareas.

Criterios de aceptación:

Given estoy en la página de login When ingreso mi email y contraseña correctos Then accedo a mi listado de tareas
Given intento iniciar sesión con credenciales incorrectas When presiono "Iniciar sesión" Then veo un mensaje de error: "Email o contraseña incorrectos"
Given he iniciado sesión exitosamente When cierro el navegador y regreso a la página Then mantengo mi sesión activa sin necesidad de volver a loguearme (asumido)
US-003 | Cerrar sesión
Como usuario autenticado,
quiero cerrar mi sesión,
para salir de mi cuenta de forma segura.

Criterios de aceptación:

Given estoy autenticado When presiono "Cerrar sesión" Then se cierra mi sesión y regreso a la página de login
Given acabo de cerrar sesión When intento acceder directamente a la URL del listado de tareas Then soy redirigido a la página de login
2. Gestión de tareas (CRUD)
US-010 | Crear una tarea con título y fecha límite
Como usuario autenticado,
quiero crear una tarea indicando un título obligatorio y una fecha límite opcional,
para registrar mis pendientes y saber cuándo debo completarlos.

Criterios de aceptación:

Given estoy en el listado de tareas When presiono "Nueva tarea" e ingreso solo un título Then la tarea se crea en estado pending sin fecha límite (asumido)
Given creo una tarea con título y fecha límite When presiono "Guardar" Then aparece en mi listado y la fecha se muestra en formato DD/MM/YYYY (asumido)
Given intento crear una tarea sin título When presiono "Guardar" Then veo un error: "El título es obligatorio"
Given acabo de crear una tarea con fecha límite When mi Google Calendar está conectado Then se crea automáticamente un evento correspondiente en mi calendario
US-011 | Agregar descripción a una tarea
Como usuario autenticado,
quiero agregar una descripción opcional a mis tareas,
para tener más contexto sobre el trabajo que debo realizar.

Criterios de aceptación:

Given creo una tarea sin descripción When presiono "Guardar" Then la tarea se guarda exitosamente sin descripción (asumido)
Given tengo una tarea creada When hago clic en ella y agrego una descripción Then la descripción se guarda
Given veo el listado de tareas When hago clic en una tarea Then puedo ver su descripción completa (asumido)
US-012 | Ver el listado de mis tareas
Como usuario autenticado,
quiero ver un listado de todas mis tareas,
para visualizar mis pendientes y saber qué tengo que hacer.

Criterios de aceptación:

Given tengo varias tareas creadas When ingreso a la página principal Then veo un listado con todas mis tareas
Given tengo más de 10 tareas (asumido) When cargo la página Then todas las tareas se cargan y la página responde en menos de 1 segundo
Given tengo 0 tareas When ingreso a la página del listado Then veo un estado vacío con un mensaje que me invita a crear mi primera tarea
US-013 | Editar una tarea existente
Como usuario autenticado,
quiero editar cualquier campo de una tarea (título, descripción, fecha límite, estado),
para actualizar mi información sin perder la tarea.

Criterios de aceptación:

Given hago clic en una tarea When cambio su título y presiono "Guardar" Then el cambio se refleja inmediatamente en el listado
Given cambio la fecha límite de una tarea When presiono "Guardar" Then si tengo Google Calendar conectado, el evento correspondiente se actualiza automáticamente
Given intento guardar una tarea sin título When presiono "Guardar" Then veo un error: "El título es obligatorio"
US-014 | Cambiar el estado de una tarea
Como usuario autenticado,
quiero marcar una tarea como completada, pendiente o archivada,
para mantener organizadas mis tareas según mi progreso.

Criterios de aceptación:

Given tengo una tarea en estado pending When presiono el checkbox o el botón para marcar como completada Then cambia a estado completed
Given tengo una tarea en estado completed When presiono el botón para marcarla como pendiente Then vuelve a estado pending
Given tengo una tarea cualquiera When presiono "Archivar" Then cambia a estado archived
Given cambio el estado de una tarea a completed o archived When esa tarea está sincronizada con Google Calendar Then el evento correspondiente se elimina o marca como completado (asumido)
US-015 | Eliminar una tarea
Como usuario autenticado,
quiero borrar una tarea que ya no necesito,
para mantener mi listado limpio y relevante.

Criterios de aceptación:

Given tengo una tarea creada When presiono "Eliminar" y confirmo Then la tarea desaparece del listado
Given borro una tarea que está sincronizada con Google Calendar When se completa la eliminación Then el evento correspondiente también se elimina de mi calendario
Given presiono "Eliminar" por error When aparece un diálogo de confirmación Then puedo cancelar la acción antes de que se elimine
3. Organización y filtrado
US-020 | Filtrar tareas por estado
Como usuario autenticado,
quiero filtrar mis tareas por estado (pendientes, completadas, archivadas),
para ver solo las tareas que me interesan en cada momento.

Criterios de aceptación:

Given tengo tareas en diferentes estados When presiono en el filtro "Pendientes" Then veo solo las tareas con estado pending
Given tengo tareas en diferentes estados When presiono en el filtro "Completadas" Then veo solo las tareas con estado completed
Given tengo tareas en diferentes estados When presiono en el filtro "Archivadas" Then veo solo las tareas con estado archived
Given tengo un filtro aplicado When presiono "Ver todas" o un botón equivalente Then se eliminan los filtros y veo todas mis tareas (asumido)
US-021 | Ordenación por relevancia (día de hoy)
Como usuario autenticado,
quiero que mis tareas se ordenen de forma que las más relevantes para "hoy" se vean primero,
para enfocarse en lo más urgente sin esfuerzo extra.

Criterios de aceptación:

Given tengo varias tareas con fechas límite diferentes When cargo el listado Then las tareas con fecha límite hoy aparecen antes que las de otras fechas (asumido)
Given tengo tareas sin fecha límite When las ordeno junto con tareas que tienen fecha Then las tareas sin fecha aparecen al final o en una sección separada (asumido)
4. Exportación
US-030 | Exportar tareas a CSV
Como usuario autenticado,
quiero exportar mis tareas a un archivo CSV,
para llevarme mis datos o usarlos en otras herramientas.

Criterios de aceptación:

Given estoy viendo mi listado de tareas When presiono "Descargar CSV" o similar Then se descarga un archivo que contiene todas mis tareas
Given exporto mis tareas Then el archivo CSV incluye al menos: título, descripción, estado y fecha límite de cada tarea
Given presiono "Descargar CSV" con filtros activos (asumido) When se genera el archivo Then incluye solo las tareas que cumplen el filtro o todas sin filtrar (criterio a definir durante refinamiento)
5. Sincronización con Google Calendar
US-040 | Conectar Google Calendar
Como usuario autenticado,
quiero conectar mi cuenta de Google a FlowSync,
para que mis tareas aparezcan automáticamente como eventos en mi calendario.

Criterios de aceptación:

Given estoy en la página de configuración (asumido) When presiono "Conectar Google Calendar" Then se abre un flujo OAuth de Google
Given completo el flujo OAuth exitosamente When regreso a FlowSync Then veo confirmación de que Google Calendar está conectado
Given mi Google Calendar está conectado When veo mis tareas con fecha límite Then aparecen como eventos en mi Google Calendar
Given tenía tareas con fecha límite antes de conectar Google Calendar When realizo la conexión Then se sincronizan automáticamente como eventos (asumido)
US-041 | Sincronizar cambios de fecha en tarea hacia Google Calendar
Como usuario autenticado,
quiero que cuando cambio la fecha límite de una tarea, el evento correspondiente en Google Calendar se actualice,
para mantener ambas herramientas sincronizadas sin trabajo manual.

Criterios de aceptación:

Given tengo una tarea con fecha límite sincronizada con Google Calendar When cambio su fecha límite en FlowSync Then el evento en Google Calendar se actualiza a la nueva fecha
Given cambio la fecha de una tarea When la API de Google no está disponible Then la fecha se guarda en FlowSync y se intenta sincronizar nuevamente después (manejo de errores razonable)
US-042 | Sincronizar completación o eliminación de tarea hacia Google Calendar
Como usuario autenticado,
quiero que cuando completo o elimino una tarea, el evento correspondiente en Google Calendar se refleje,
para mantener ambas herramientas en sincronía.

Criterios de aceptación:

Given tengo una tarea completada en FlowSync y sincronizada con Google Calendar When la marco como completada Then el evento correspondiente se marca como completado o se elimina en Google Calendar (asumido)
Given elimino una tarea en FlowSync When esa tarea estaba sincronizada con Google Calendar Then el evento correspondiente se elimina de mi calendario
Given cambio el estado de una tarea a archived When estaba sincronizada con Google Calendar Then el evento se elimina o se marca como no relevante (criterio a definir durante refinamiento)
US-043 | Desconectar Google Calendar
Como usuario autenticado,
quiero desconectar mi Google Calendar de FlowSync,
para dejar de sincronizar sin perder mis tareas.

Criterios de aceptación:

Given tengo Google Calendar conectado When presiono "Desconectar" y confirmo Then se revoca la autorización y FlowSync deja de sincronizar
Given desconecto Google Calendar When presiono "Confirmar" Then mis tareas en FlowSync se conservan (no se eliminan)
Given acabo de desconectar Google Calendar When creo nuevas tareas con fecha Then no se sincronizan con Google Calendar
📊 Tabla Resumen
Módulo	Historias	Total
Autenticación y gestión de cuenta	US-001, US-002, US-003	3
Gestión de tareas (CRUD)	US-010, US-011, US-012, US-013, US-014, US-015	6
Organización y filtrado	US-020, US-021	2
Exportación	US-030	1
Sincronización con Google Calendar	US-040, US-041, US-042, US-043	4
TOTAL	16
🔍 Ambigüedades detectadas en el PRD (sin historias inventadas)
Ordenación exacta en US-021: El PRD dice "el listado se muestra de forma que las más relevantes para 'hoy' sean visibles primero" pero el criterio exacto no está especificado. ¿Por fecha de vencimiento más cercana? ¿Tareas de hoy antes de futuras? ¿Cómo se tratan las tareas sin fecha?
Sincronización inversa (Google → FlowSync): El PRD marca esta dirección como "deseable pero su alcance debe validarse con un spike técnico". No incluí historias para editar eventos en Google Calendar y que se reflejen en FlowSync, como se recomienda en la nota de producto.
Comportamiento de archived en Google Calendar (US-042): Cuando se archiva una tarea, ¿se elimina el evento de Google Calendar o simplemente se marca de otra forma? El PRD no lo especifica explícitamente.
Retento de sincronización fallida: El PRD menciona que las tareas se guardan aunque falle la sincronización y que se reintenta "más tarde", pero no especifica el mecanismo (cuándo se reintenta, cuántas veces, qué pasa si sigue fallando).
💡 Recomendaciones para el Product Owner
Spike técnico de zonas horarias (pre-refinamiento): Aclarar cómo se mapean las fechas límite de tareas (sin hora) a eventos de Google Calendar (con hora). ¿Tarea con fecha 15/06 = evento de todo el día? ¿Evento a las 09:00 AM del usuario? Esto afecta a US-040 y US-041.
Sincronización inversa scope validation: Antes de refinar US-041, validar con el equipo técnico si es viable que los cambios en Google Calendar (editar un evento) se reflejen en FlowSync, o si eso se deja explícitamente para post-MVP. La nota del PRD sugiere posponer, pero la claridad aquí evita sorpresas en desarrollo.