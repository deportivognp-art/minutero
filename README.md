# Minutero

Grabadora de juntas en el navegador: transcribe en vivo, permite revisar y corregir la transcripción, y al aprobar la revisión arma la minuta (acuerdos, tareas y fechas) para copiar o descargar en Word o Markdown.

## Uso

Abre la página publicada en Chrome o Edge de computadora y permite el micrófono. El reconocimiento de voz del navegador necesita internet y un enlace `https://`; abierto con doble clic (`file://`) el micrófono suele quedar bloqueado.

- **Grabar:** captura nombre, fecha, lugar, asistentes y orden del día; marca momentos como acuerdo, tarea o importante.
- **Revisión:** corrige el texto y palomea los 5 puntos; al completarlos se arma la minuta.
- **Minuta:** copia o descarga en Word o `.md`.
- **Copiar transcripción para el asistente:** para pegarla en Claude con el skill `minuta-juntas` y obtener la minuta en PDF con la plantilla BESCO.

Las juntas se guardan solo en el navegador de cada persona (localStorage); no se envían a ningún servidor propio.

## Publicación

Sitio estático sin compilación: Netlify publica la raíz del repositorio (ver `netlify.toml`).
