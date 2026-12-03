# La gramola de las canciones de nuestra historia · V0.1.1

Gramola web estática con seis botones configurables, reproducción híbrida YouTube/MP3, estética vintage y controles comunes. Sin servidor, claves API ni dependencias de compilación.

## Publicación en GitHub Pages

1. Crea un repositorio público, por ejemplo `la-gramola` (GitHub Free permite Pages en repositorios públicos).
2. Extrae el ZIP. Sube `index.html`, `catalogo.js`, `README.md`, `.nojekyll` y la carpeta `audio` con `demo.mp3` a la raíz del repositorio. No subas el ZIP sin extraer.
3. En Settings > Pages, en Build and deployment selecciona Deploy from a branch, rama `main` y carpeta `/(root)`. Pulsa Save.
4. Abre la URL que aparece en Pages, cuando la publicación esté disponible. La forma habitual es `https://TU-USUARIO.github.io/la-gramola/`.
5. Pulsa «Probar sonido de demostración» para comprobar el audio MP3 original incluido.

## Añadir canciones sin editar código

Abre Configuración (también se abre al tocar un botón vacío). Introduce título, artista opcional y fuente para cada botón. Los enlaces de YouTube admiten URL normal, youtu.be, shorts, live, embed o ID de 11 caracteres. Para MP3 escribe una ruta como `audio/tema-01.mp3` después de subir el archivo correspondiente, o una URL directa HTTPS de audio. Los enlaces a páginas que no son audio directo no funcionan como MP3.

«Guardar en este dispositivo» guarda el catálogo únicamente en ese navegador. «Descargar catálogo» genera un archivo `catalogo.js` con los datos del formulario: reemplaza el del repositorio para publicar los cambios para todos. Si habías guardado una edición local, pulsa «Restaurar catálogo publicado» para que tu dispositivo vuelva a leer la versión del repositorio. El catálogo local prevalece sobre el publicado hasta restaurarlo. La configuración no es un sistema de administración privado ni de subida de archivos.

## Cambiar una canción de YouTube a MP3

1. Sube el archivo autorizado a la carpeta `audio` (recomendamos nombres sin espacios ni acentos).
2. En Configuración, selecciona MP3 y escribe `audio/nombre.mp3`.
3. Descarga el catálogo y sustituye `catalogo.js` en GitHub para actualizar la versión compartida. Guarda localmente si deseas probar primero.

También puedes editar directamente `catalogo.js`: `tipo` debe ser `youtube` o `mp3`, y `fuente` el enlace o ruta correspondiente. No se modifican los seis botones ni el reproductor al sustituir las fuentes.

## Controles

Cada botón reproduce desde el principio. Reproducir/pausar, detener, anterior/siguiente y barra de progreso. Anterior y siguiente saltan botones vacíos. Individual se detiene al terminar; Consecutivo reproduce los botones configurados siguientes hasta el último; Repetir canción reinicia la pista actual. El vinilo y las barras animadas indican reproducción (no son un analizador de frecuencia real). El reproductor oficial de YouTube permanece visible, con un enlace de apertura alternativo. YouTube puede impedir la inserción, exigir un toque adicional para reproducir o mostrar publicidad. En iOS el volumen puede depender del dispositivo. No se promete reproducción sin conexión ni en segundo plano.

## Validación de la base V0.1

Comprobación de sintaxis JavaScript; prueba Chromium en memoria (la navegación directa está bloqueada en el entorno de pruebas): seis botones, interfaz de 430 px sin desbordamiento, reproducción/pausa/reanudación/parada de la muestra MP3 mediante blob, validación de enlace, guardado/restauración con almacenamiento simulado, cambio entre MP3 y una simulación de la API YouTube. No se verificó la API real de YouTube, la persistencia real de localStorage, la publicación GitHub Pages ni dispositivos físicos. Deben comprobarse con canciones reales en la URL publicada. Usa solamente archivos que tengas derecho a publicar; GitHub Pages es público por defecto.

Documentación: https://developers.google.com/youtube/iframe_api_reference y https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Cambios V0.1.1

Nombre personalizado y seis enlaces de YouTube precargados en el orden facilitado. Se conserva el soporte MP3. El subtítulo elegido es «Seis canciones. Una historia.». Se usa una nueva clave de almacenamiento local para evitar que un catálogo vacío de V0.1 oculte las canciones nuevas; las ediciones locales anteriores no se migran. Los títulos se han identificado mediante referencias públicas; la reproducción de cada vídeo dentro de GitHub Pages aún debe verificarse.

1. Clocks — Coldplay: https://youtu.be/PFW2uSCZ0uE
2. A Sky Full of Stars — Coldplay: https://youtu.be/yaOPMLfitMc
3. Bachata en Fukuoka — Juan Luis Guerra: https://youtu.be/_4NBD3SqBwg
4. Baby Shark Dance — Pinkfong: https://youtu.be/1m8IyfG925Q
5. Titanium / Pavane — The Piano Guys: https://youtu.be/fz4MzJTeL0c
6. Claro de luna (Clair de lune) — Claude Debussy: https://youtu.be/X-Xxqt6Xdio
