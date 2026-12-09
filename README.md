<p align="center">
  <img src="vista-previa.png" alt="WyzShorts: de video largo a Short vertical, en minutos" width="760">
</p>

# WyzShorts

[English](README.en.md) | Español

![Versión](https://img.shields.io/github/v/release/costafabriciojair/wyzshorts?label=versi%C3%B3n&color=e41b1b)
![Windows 10 o superior](https://img.shields.io/badge/Windows-10%20o%20superior-e41b1b)
![Gratis](https://img.shields.io/badge/precio-gratis-e41b1b)

Programa gratis para Windows que convierte videos largos de YouTube, de X o de tu PC en **Shorts verticales** listos para subir: recorte vertical, subtítulos palabra por palabra, voz con IA, textos en pantalla, miniaturas y textos de publicación. Todo se procesa en tu computadora, sin cuentas y sin marca de agua.

**[Descargar para Windows](https://github.com/costafabriciojair/wyzshorts/releases/latest/download/WyzShorts_Setup.exe)** | [Página web](https://costafabriciojair.github.io/wyzshorts/) | [Todas las versiones](https://github.com/costafabriciojair/wyzshorts/releases)

Tutoriales en video (en español): [Cómo crear tu primer short](https://youtu.be/MdcdTqlOW7w) | [Cómo activar el plan Pro](https://youtu.be/6zZ3GDwFaYw)

## Funciones

- **Tres formas de cargar videos:** links de YouTube, links de X o archivos de tu computadora, con vista previa antes de empezar.
- **Formato vertical 1080×1920:** el clip va centrado sobre un fondo desenfocado o a pantalla casi completa, con la zona del video que querés conservar.
- **Subtítulos palabra por palabra:** dos estilos (texto amarillo animado o caja negra con letras blancas que tapa los subtítulos originales), con traducción al español y un editor para corregir frases.
- **Voces con IA gratis:** lista de voces con una muestra de unos 10 segundos para escuchar antes de elegir.
- **Textos en pantalla:** gancho al inicio, pregunta final para generar comentarios y un texto extra opcional en el segundo que elijas, con animaciones a elegir.
- **Música opcional:** elegís una canción de tu carpeta `musica` y el segundo en que empieza.
- **Miniaturas con distintos diseños:** cambian la tipografía y la composición, no solo el fotograma. Elegís el fotograma a mano.
- **Paquete de publicación:** títulos, descripción, hashtags y comentario fijado, con un botón Copiar en cada uno.
- **Crédito del clip original** cuando lo cargás desde un link de X.
- **Sin marca de agua** ni logos en tus videos.
- **Cada short en su propia carpeta de salida.** Los borradores son temporales y solo se guarda lo que vos elegís guardar.
- **Interfaz con pestañas:** Crear, Voces y textos, Miniaturas, Resultado, Asistente IA y Plan Pro.
- **Asistente IA (plan Pro):** escribís un cambio con tus palabras, como "cortalo 2 segundos antes", y el asistente lo propone para que lo apruebes. Necesita Ollama instalado en tu PC.
- **Avisos útiles:** te avisa cuando hay una versión nueva y cuando tu plan Pro está por vencer, y tiene un botón para copiar el registro de errores si algo falla.

## Instalación

1. Descargá `WyzShorts_Setup.exe` desde [Releases](https://github.com/costafabriciojair/wyzshorts/releases/latest) o desde la [página web](https://costafabriciojair.github.io/wyzshorts/).
2. Ejecutalo. Se instala solo para tu usuario, en `%LOCALAPPDATA%\WyzShorts`, y no pide permisos de administrador.
3. Al terminar, abrí WyzShorts desde el acceso directo. La primera vez muestra una pantalla de bienvenida.

El instalador no está firmado con un certificado de código, así que Windows SmartScreen puede mostrar un aviso azul. Para continuar: **Más información → Ejecutar de todas formas**. Algunos antivirus también pueden marcarlo por error.

**Requisitos:** Windows 10 o superior e internet. No hace falta instalar Python ni ffmpeg: el instalador ya trae todo. La primera vez, el programa descarga modelos de voz y de transcripción y tipografías, así que tarda un poco más.

## Plan gratis y plan Pro

| | Gratis | Pro |
|---|---|---|
| Todas las funciones de creación | Sí | Sí |
| Sin marca de agua | Sí | Sí |
| Anuncio corto antes de guardar | Sí (una vez por short) | No |
| Asistente IA | No | Sí |
| Precio | Gratis | US$ 2 por mes o US$ 15 por año |

**Cómo conseguir la clave Pro:**

1. Pagá el plan en la [página web](https://costafabriciojair.github.io/wyzshorts/#planes) con PayPal o Mercado Pago.
2. En la app, abrí **Plan Pro** y tocá **Copiar** en el código de tu PC.
3. Escribí a `wyzshorts24@gmail.com` con el comprobante del pago y ese código.
4. Te respondo con tu clave. Pegala en **Plan Pro** y tocá **Activar**.

Cada clave se emite para una sola computadora y tiene fecha de vencimiento. No se renueva sola: al vencer, la app vuelve al plan gratis y podés pedir una nueva.

## Cómo funciona

1. **Descarga** el video con [yt-dlp](https://github.com/yt-dlp/yt-dlp) o usa el archivo que subiste.
2. **Transcribe** el audio con [faster-whisper](https://github.com/SYSTRAN/faster-whisper) y traduce los subtítulos al español con deep-translator.
3. **Genera la voz** con [Kokoro](https://github.com/thewh1teagle/kokoro-onnx) o con las voces en línea de [edge-tts](https://github.com/rany2/edge-tts).
4. **Arma el short** vertical con [ffmpeg](https://ffmpeg.org/): recorte, subtítulos, textos en pantalla, voz y música.
5. **Crea las miniaturas** con Pillow y NumPy, y escribe el paquete de publicación.

La interfaz es una página local (Flask, en `127.0.0.1`) que se muestra en una ventana de Windows con pywebview. No es accesible desde otras computadoras.

## Privacidad y seguridad

- **Sin cuentas.** Tus videos, shorts y miniaturas se procesan en tu PC y no se suben a ningún servidor del autor.
- **Conexiones a internet del programa:**
  - Descargar los videos de los links que pegues.
  - Voces en línea y traducción de subtítulos (se envían a servicios de terceros los textos que se leen o traducen).
  - La primera vez, descargar modelos, tipografías y componentes; y al abrir, actualizar yt-dlp y edge-tts.
  - Consultar a GitHub si hay una versión nueva (como máximo cada 6 horas).
  - En el plan gratis, mostrar la página del anuncio.
- **Anuncios del plan gratis:** antes de guardar se abre una página alojada en GitHub Pages con un banner de la red Adsterra. WyzShorts no controla esos anuncios ni sus cookies. El plan Pro no los muestra.
- **Qué escribe en tu equipo,** dentro de la carpeta de instalación: tus ajustes y textos recientes (`memoria.json`), el registro de errores (`registro.txt`), tu clave Pro (`licencia.json`) y una marca de que ya viste la bienvenida (`bienvenida.ok`), además de las carpetas de salida, borradores, modelos y música. Desde la app podés borrar lo que recuerda.
- **Claves Pro firmadas.** La app verifica la firma digital de tu clave sin conexión, con una clave pública incluida. La clave privada nunca está en la app.
- **Código de PC.** Es un identificador corto calculado con un hash a partir de un dato de Windows. No revela tu nombre ni tus archivos y sirve solo para atar la clave a tu computadora.
- **Sin administrador ni servicios.** Se instala para tu usuario y no instala drivers ni servicios.
- **Registro de errores:** si algo falla, el botón **Copiar registro de errores** (pestaña Resultado) copia datos técnicos y rutas de carpetas de tu PC. Lo mandás vos si querés ayuda.

Más detalles en la [política de privacidad](https://costafabriciojair.github.io/wyzshorts/privacidad.html) y en los [términos de uso](https://costafabriciojair.github.io/wyzshorts/terminos.html).

## Límites y avisos

- Por ahora solo para Windows. La interfaz y los textos que genera están en español.
- Vos sos responsable de los videos que cargues: necesitás permiso para usarlos y tenés que respetar los términos de cada plataforma.
- Edge TTS usa un servicio en línea de Microsoft de forma no oficial: puede cambiar o dejar de funcionar. Revisá sus condiciones antes de usarlo en videos monetizados.
- Las canciones que pongas en la carpeta `musica` también son tu responsabilidad.
- WyzShorts es una herramienta independiente: no está afiliada ni respaldada por YouTube, X, Rockstar Games, Take-Two Interactive ni por ninguna otra empresa mencionada.
- El código de WyzShorts no es abierto. El programa se usa bajo los [términos de uso](https://costafabriciojair.github.io/wyzshorts/terminos.html). Los componentes de terceros que incluye tienen sus propias licencias, listadas en el archivo `LICENCIAS_Y_AVISOS.txt` que se instala con el programa.

## Soporte y apoyo

- Dudas o problemas: `wyzshorts24@gmail.com`.
- Si te sirvió, podés [invitarme un cafecito](https://cafecito.app/wyzshorts) para que siga mejorando.
