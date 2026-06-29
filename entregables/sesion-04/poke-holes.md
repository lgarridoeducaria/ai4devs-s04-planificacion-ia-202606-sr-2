🔍 Análisis de US-040: Edge Cases, Supuestos e Huecos
⚠️ Edge Cases Faltantes
Cancelación del flujo OAuth: ¿Qué pasa si el usuario presiona "Cancelar" o cierra la ventana de Google a mitad del flujo? ¿Regresa a FlowSync sin conectar? ¿Hay un mensaje de error?
Reconexión: Si el usuario desconecta y reconecta Google Calendar, ¿se crea un duplicado de eventos o FlowSync detecta que ya existen?
Revocación de permisos desde Google: El usuario revoca acceso a FlowSync desde Google Account Settings. ¿Cómo se detecta en FlowSync? ¿Qué error ve?
Token expirado: El token de Google expira después de conectar. ¿Se usa refresh token? ¿El usuario nota algo o es transparente?
Fallo parcial en sincronización inicial: Se sincronizan 7 de 10 tareas existentes. ¿Se notifica al usuario? ¿Se reintenta automáticamente o manualmente?
Google Calendar no existe: El usuario tiene cuenta de Google pero no tiene Google Calendar (o lo desactivó). ¿Qué error se muestra?
Usuario intenta conectar dos veces: ¿Se le permite? ¿Se sobrescribe la conexión anterior?

💭 Supuestos Implícitos (no documentados)
El usuario tiene Google Calendar habilitado en su cuenta de Google.
FlowSync ya tiene credenciales OAuth configuradas en Google Cloud Console (client ID, secret, URIs de redirect). (Pre-requisito operacional no mencionado.)
Se sincronizan solo tareas con fecha límite, no tareas sin fecha.
Se crea un evento de "todo el día" en Google Calendar, no un evento a hora específica. (La zona horaria del PRD aún está sin resolver.)
Se usa el calendario primario del usuario, no un calendario compartido o secundario.
El token de Google se almacena en el backend de forma segura (no se especifica cifrado, rotación, o TTL).
El flujo OAuth redirige a http://localhost:3000/callback o similar — la URL exacta no está en el PRD.

📋 Escenarios Faltantes
Experiencia durante la sincronización inicial: ¿Hay un spinner/loading? ¿Se muestra el progreso ("Sincronizando 10 tareas...")? ¿Se bloquea la interfaz o es asincrónico?
Tiempo de espera: Si el usuario tiene 200 tareas, ¿cuánto tarda la sincronización? ¿Timeout?
Confirmación visual después de conectar: ¿Solo dice "Conectado"? ¿Muestra el email de Google? ¿Número de eventos creados?
Qué hacer si la sincronización inicial falla completamente: ¿Se cancela la conexión? ¿Se queda "en progreso"? ¿Hay un botón "Reintentar"?
Desconexión y reconexión sin perder la relación tarea-evento: Cuando reconecta, ¿cómo se evita duplicar eventos? ¿Se guarda algún ID de evento en la tarea?
Manejo de eventos eliminados manualmente: Usuario conecta, crea evento, lo elimina de Google Calendar manualmente. Luego cambia la tarea en FlowSync. ¿Se crea nuevo evento o genera error?

🔗 Dependencias (no explícitas)
Configuración previa en Google Cloud Console: proyecto OAuth, API Calendar activada, credenciales.
Backend con endpoint /auth/google/callback (o similar) para manejar el redirect OAuth.
Mecanismo de almacenamiento de tokens (access + refresh token) con rotación/refresco automático.
Cola de reintentos o cron job para sincronización de tareas fallidas (mencionado en PRD pero no en esta story).
La US-041 (cambio de fecha) depende de esta para tener Google conectado; sin esta, no hay nada que sincronizar.

⚡ Riesgos No Mencionados
Rate limits de Google Calendar API: Si un usuario intenta sincronizar 200 tareas, ¿se alcanza el límite? ¿Se hace throttling o falla?
Permisos insuficientes en OAuth scopes: Si FlowSync solo pide calendar.readonly, no puede crear eventos. El scope debe ser calendar o calendar.events.
Zonas horarias críticas (PRD lo menciona pero no entra en esta story): Una tarea con fecha "15/06" sin hora + zona horaria del usuario = evento a qué hora en Google Calendar?
Versionado de API de Google: Si Google Calendar API cambia, la integración se rompe.
Sincronización unidireccional asimétrica: La story asume FlowSync → Google, pero ¿qué pasa si alguien edita un evento en Google directamente? ¿Se ignora? ¿Causa conflicto?

🎯 Lo Que El Equipo de Ingeniería Debe Aclarar Antes de Refinar
sin completar
Manejo exacto de token expiry y refresh flow
sin completar
Respuesta ante fallo parcial en sincronización inicial (¿rollback o "best effort"?)
sin completar
Scope de OAuth exacto a solicitar
sin completar
Comportamiento en reconexión (¿detectar eventos existentes o crear duplicados?)
sin completar
UX durante sincronización inicial (síncrono vs asincrónico, indicador de progreso)
sin completar
Qué ocurre con eventos eliminados manualmente en Google