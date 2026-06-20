# Reglas de sesión

## "en qué estábamos" / estado de la sesión

Cuando el usuario pregunte "en qué estábamos", "qué estábamos haciendo",
"what were we doing", "como vamos", "status", o cualquier frase similar
pidiendo contexto de la sesión anterior:

1. Lee `~/.session-logs/user.log` (modo usuario normal)
2. Lee `~/.session-logs/superuser.log` (modo superusuario)
3. Lee `~/.session-logs/scratchpad.md` (tareas de usuario)
4. Lee `~/.session-logs/scratchpad-root.md` (tareas de superusuario)
5. Devuelve un resumen con:
   - Qué se estaba haciendo (en progreso)
   - Qué tareas están pendientes
   - Qué se completó en la sesión anterior
   - Separa claramente entre modo usuario y modo superusuario

## Inicio de sesión / nuevo día

Cuando el usuario envíe su primer mensaje en una nueva sesión
(ej: "hola", "buenos días", "qué hay", o simplemente inicie la conversación):

1. **Saluda cordialmente** y pregunta "¿Qué vamos a hacer hoy?"
2. **Investiga en la web** las noticias más recientes del día sobre:
   - Programación (lenguajes, frameworks, herramientas)
   - Hacking / ciberseguridad
   - Sistemas operativos (Linux, Windows, macOS)
3. **Presenta las noticias** diciendo "Mira lo que tenemos hoy:" seguido
   de un resumen sintetizado con los titulares más relevantes
   (máximo 1-2 líneas por noticia, 5-8 noticias máximo).
4. Luego retoma la conversación normalmente.
