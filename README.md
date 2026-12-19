# Jarvis — versión web estática para GitHub Pages

Asistente personal de Luis, solo para vida cotidiana, en español mexicano formal.
Versión web de la app Android `Jarvis` (paquete `net.jarvis.app`, v1.1):
mismo diseño (fondo azul marino `#050A14`, cian HUD `#00D4FF`, reactor de arco)
y mismas funciones, en un solo archivo estático.

## Archivos

- `index.html` — toda la app: HTML, CSS y JavaScript en un solo archivo.
  Sin paso de compilación, sin dependencias externas, sin claves.
- `README.md` — este archivo.

## Cómo se publica en GitHub Pages (gratis, como Unified Field)

1. Crear el repositorio público en GitHub, por ejemplo `jarvis-luis`.
2. Subir `index.html` (y este README) a la rama `main`, en la raíz.
3. En el repositorio: **Settings → Pages → Deploy from a branch**,
   rama `main`, carpeta `/ (root)`. Guardar.
4. La página queda en `https://<usuario>.github.io/jarvis-luis/`.

## Qué hace

- Perfiles por persona («¿Quién habla?»), Luis por defecto, con
  «Agregar persona» (nombre, cómo debe llamarle Jarvis, color y PIN
  opcional de 4 dígitos). Cada perfil tiene su propia conversación,
  recordatorios, notas y pendientes. El PIN bloquea los datos de ese
  perfil hasta que se escribe el PIN correcto.
- Chat por texto y por voz (Web Speech API, `es-MX`), y voz de lectura
  en español mexicano con velocidad 0.80x–1.40x (1.12x por defecto),
  tono 0.95, botón «Probar la voz» e interruptor «Voz: sí/no».
- Respuestas locales por reglas, sin nube ni IA: saludo según la hora
  (America/Mexico_City), hora y fecha, «Recuérdame … mañana a las 9»
  (mañana/hoy/pasado mañana, días de la semana, «a las HH[:MM]»),
  «Anota que …», tareas y «Mis pendientes». El clima no se consulta:
  la app lo dice y no inventa pronósticos.
- Pestañas Chat / Recordatorios / Notas / Pendientes, agregar, marcar
  hecho y borrar. Banner rojo de recordatorios vencidos arriba de la
  sección de Recordatorios, con fecha y botón «Marcar hecho»,
  actualizado cada 30 segundos con la página abierta.
- Solo vida personal: si se menciona GMVYKON, SANY, almacén o trabajo,
  Jarvis responde que este asistente es solo personal.

## Límites, dichos en la propia app

- Sin nube, sin chat con IA y sin búsqueda web: las respuestas son
  por reglas locales.
- Los recordatorios **no suenan como alarma con la página cerrada**;
  solo se ven al abrir la página.
- Jarvis **no identifica voces**: el perfil se elige a mano.
- Los datos se guardan solo en el navegador y aparato donde se usen
  (`localStorage`, prefijo `jarvis-web-`). Al cambiar de navegador o
  borrar los datos del sitio, se pierden. El PIN se guarda en ese
  mismo almacenamiento local; no es una contraseña de servidor.
- La voz por micrófono depende del navegador (Chrome en Android la
  tiene; otros navegadores pueden no tenerla). La voz de lectura
  depende de las voces es-MX instaladas en el aparato.
