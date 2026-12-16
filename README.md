# Letra y traducción

Reproductor para practicar inglés con canciones. Carga tu propio audio y tu letra con tiempos (.lrc); la letra en inglés se resalta en sincronía y, debajo y más pequeña, aparece la traducción al español.

## Uso

Abre `index.html` en el navegador (celular o PC) y toca **Cargar mi canción**:

1. Elige el archivo de audio.
2. Pega o abre la letra en inglés con tiempos (.lrc).
3. Opcional: pega la traducción al español (con tiempos, o una línea por verso en el mismo orden). Si un solo .lrc trae cada línea en inglés seguida de su traducción con el mismo tiempo, deja este campo vacío.

### Paquete .zip o .rar

En lugar de elegir los archivos uno por uno, puedes cargar (o arrastrar a la página) un `.zip` o `.rar` que contenga:

- el video (MP4) o audio de la canción,
- la letra en inglés, por ejemplo `Cancion.lrc`,
- la traducción con el mismo nombre más `-esp`, por ejemplo `Cancion-esp.lrc`.

La canción se carga sola. Las librerías para descomprimir (fflate y node-unrar-js, ambas MIT) van incluidas en `index.html`, así que no necesita internet. No se admiten paquetes con contraseña ni `.7z`.

Cada canción cargada entra en una lista de reproducción automática, arranca sola y pasa a la siguiente al terminar. Reproduce MP3, M4A y MP4 (si es un video, se muestra de fondo). Admite además un video de fondo opcional (en bucle y sin sonido). Incluye velocidad, repetir línea, tamaño de letra y biblioteca guardada en el navegador (IndexedDB). No incluye letras ni audio de canciones: los aportas tú.
