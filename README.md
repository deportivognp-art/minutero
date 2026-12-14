# Minutero

Grabadora de juntas en el navegador: transcribe en vivo, permite revisar y corregir la transcripción, y al aprobar la revisión arma la minuta (resumen, acuerdos, tareas y fechas) y la descarga en PDF con la plantilla BESCO, o en Word y Markdown.

## Uso

Abre la página publicada en Chrome o Edge de computadora y permite el micrófono. El reconocimiento de voz del navegador necesita internet y un enlace `https://`; abierto con doble clic (`file://`) el micrófono suele quedar bloqueado.

- **Grabar:** captura nombre, fecha, lugar, carpeta, idioma, asistentes y orden del día; transcribe en vivo, guarda el audio y marca momentos como acuerdo, tarea o importante.
- **Vocabulario personalizado:** corrige palabras que el dictado entiende mal (por ejemplo `chiler → chiller`).
- **Revisión:** corrige el texto, busca, renombra hablantes y escucha el audio desde la hora de cada línea; al palomear los 5 puntos se arma la minuta.
- **Mapa mental** de temas, acciones y pendientes (descarga PNG o SVG).
- **Preguntar sobre la junta** y **traducir la minuta** (con IA solo en la versión de claude.ai; sin IA, la pregunta muestra las partes de la transcripción que la tratan).
- **Compartir** el PDF (menú del sistema o correo) y **exportar** la transcripción en TXT, SRT o CSV y el audio.
- **Mis juntas:** búsqueda en títulos, transcripciones y minutas, y filtro por carpeta.
- **Editar y seguimiento:** en la minuta, "Editar minuta y seguimiento" permite corregir el texto y anotar el estatus (Pendiente, En proceso, Cumplida, Cancelada) y el avance de cada acción; también trae las acciones abiertas de una junta anterior. El seguimiento sale en el PDF.
- **Minuta:** descarga el PDF con la plantilla BESCO (si faltan asistentes, la app los pide antes), o copia y descarga en Word o `.md`. Sin conexión a Claude, el resumen se arma automáticamente de la transcripción.
- **Copiar transcripción para el asistente:** para pegarla en Claude con el skill `minuta-juntas` y obtener la minuta en PDF con la plantilla BESCO.

Las juntas se guardan solo en el navegador de cada persona (localStorage); no se envían a ningún servidor propio.

## Publicación

Sitio estático sin compilación: Netlify publica la raíz del repositorio (ver `netlify.toml`).
