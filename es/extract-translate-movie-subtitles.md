---
title: Extraer y traducir los subtítulos de una carpeta de películas
tool: Claude Code (o Claude con la carpeta conectada), en macOS con Homebrew
use-when: Tienes películas en subcarpetas con el subtítulo en inglés incrustado en el video (o en un .srt aparte) y quieres el original y la versión en español como archivos .srt (usa la pista en español si el video ya la trae; si no, traduce)
requires: Abrir la sesión en la carpeta raíz que contiene las películas
tags: [subtitles, ffmpeg, translation, movies, srt]
---

Quiero extraer y traducir los subtítulos de las películas que hay en esta carpeta. Estoy en la carpeta raíz y cada película está dentro de alguna subcarpeta. Trabajo en macOS.

## 1. Revisa las herramientas
Comprueba si están instaladas ffmpeg y ffprobe (ffprobe viene con ffmpeg). Si faltan, instálalas con `brew install ffmpeg`. Si más adelante necesitas otra herramienta, dime cuál es y para qué sirve antes de instalarla con brew.

## 2. Busca las películas
Recorre todas las subcarpetas buscando videos (.mkv, .mp4, .m4v, .avi, .mov). Ignora los archivos de muestra o tráiler (los que tengan "sample" o "trailer" en el nombre o pesen menos de 200 MB). Muéstrame la lista de películas que encontraste antes de seguir.

## 3. Busca el subtítulo de cada película
- Si en la carpeta ya hay un .srt en inglés, úsalo y no extraigas nada.
- Si no hay, revisa con ffprobe qué pistas de subtítulos trae el video incrustadas (idioma, formato y si es "forced").
- Elige la pista en inglés que esté completa: no la "forced" (esa solo traduce partes sueltas) y, si hay dos, la normal antes que la SDH (la que describe sonidos para personas sordas).
- Si la pista es de texto (subrip, ass, mov_text), extráela con ffmpeg a .srt.
- Si la pista es de imagen (hdmv_pgs_subtitle o dvd_subtitle), no se puede pasar directo a texto: avísame y propónme una forma de leerla con OCR antes de hacer nada.
- Revisa también si ya hay subtítulos en español, en un .srt aparte o en una pista incrustada. Aplica los mismos criterios: completa, no "forced" y la normal antes que la SDH. Si hay varias, prefiere la de español latinoamericano antes que la de España.
- Si el video no trae subtítulos en inglés, anótalo. Si tiene en español, guarda igual el `.es.srt`; si no tiene ninguno de los dos, sigue con la siguiente película.

## 4. Guarda el original sin tocarlo
Guarda el subtítulo extraído en la misma carpeta del video, con el mismo nombre del video terminado en `.en.srt` (por ejemplo, `Pelicula.en.srt`). Esta es la versión raw: no corrijas ni cambies el texto ni los tiempos.

Única limpieza permitida, siempre que extraigas una pista (en inglés o en español): quita las etiquetas de fuente, tamaño y negrita general que agrega ffmpeg al convertir a .srt (por ejemplo, `<font face="Trebuchet MS" size="45"><b>`), porque algunos reproductores las muestran como texto. Conserva las cursivas (`<i>`), las posiciones (`{\an8}`) y todo el texto, y comprueba que la cantidad de subtítulos sea la misma antes y después.

## 5. Consigue la versión en español
El resultado es `Pelicula.es.srt`, en la misma carpeta del video.

**Si ya hay subtítulos en español, úsalos y no traduzcas.** Extrae la pista a `.es.srt` (o copia el .srt existente con ese nombre) sin cambiar el texto ni los tiempos, con la misma limpieza de etiquetas del paso 4. Es normal que no tenga la misma cantidad de subtítulos que el `.en.srt`. Si la pista es de imagen, avísame antes de decidir entre OCR y traducir. Si solo hay español de España, úsalo e indícalo en el resumen.

**Si no hay, traduce** a partir del `.en.srt`, con estas reglas:
- Deja igual la numeración, los tiempos y los saltos de línea. Traduce solo el texto.
- Traduce de forma natural, no literal, en español latinoamericano neutro. Adapta los modismos, los chistes y las groserías, y respeta el tono de cada personaje.
- Máximo 2 líneas por subtítulo y unos 42 caracteres por línea. Si una frase queda muy larga, acórtala sin perder el sentido.
- Usa siempre los mismos nombres, apodos y términos, y el mismo trato (tú o usted) entre los personajes durante toda la película.
- Deja las etiquetas como `<i>` o `{\an8}` en su lugar.
- Si el archivo es largo, tradúcelo por partes sin saltarte ningún subtítulo y, al final, comprueba que el `.es.srt` tenga exactamente los mismos subtítulos que el `.en.srt`.

## 6. Reglas generales
- Nunca modifiques ni borres los videos.
- Única excepción a la regla anterior: elimina siempre las pistas de audio que no sean del idioma original de la obra (por ejemplo, en un anime conserva solo el japonés). Hazlo con ffmpeg sin recodificar (`-c copy`), conservando el video, los subtítulos y los capítulos, en un archivo temporal que reemplace al video solo después de comprobar que quedó bien. Si no hay pista en el idioma original o no puedes identificarla con seguridad, no quites nada y avísame.
- Si ya existe un `.es.srt`, no lo sobrescribas: pregúntame primero.
- Procesa una película a la vez.

## 7. Resumen final
Termina con una tabla que muestre, por cada película, de dónde salió el subtítulo (archivo .srt o pista incrustada), si el español se extrajo o se tradujo, y cualquier problema que haya aparecido.
