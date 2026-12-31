# ElevenLabs: cuenta paga para voz y video (2026-12-30)

Agustín paga ElevenLabs (entra con su Google). La sesión está abierta en Chrome 9445 (chrome-maplish). Plan Creator, 131.000 créditos/mes, renueva 6/1/2027 (quedaban 31.626 el 30/12 antes de generar varios clips). Veo 3.1 Lite (el modelo del curso): clip 9:16 720p 8 s con audio. Generar gasta créditos: pedir OK. Lectura: claude-navegador\maplish\ar_eleven_ver.js.

## Flujo (scripts claude-navegador\maplish)
ab_img.js prompt.txt (imagen 9:16 con la abuela de referencia) -> ab_bajar.js -> ab_vid_prep.js imagen prompt.txt -> ab_vid_gen.js -> ab_vid_hd.js (el src del historial es 480p; el original 720p sale con "Descargar") -> ab_vc.js salida.mp3 "Voz" entrada.mp3 (Voice Changer v2, mantiene tiempos y labios) -> ffmpeg. Imagen de cada toma: ab_img2.js con la imagen del clip 1 como referencia. Lote: ab_lote.sh "" "2 3 4" (saltea los _hd ya bajados). Buscador de voces: ab_voces2.js.

## Abuela Rosa
- Voz ELEGIDA por Agustín: "Gabriela" (mexicana madura, Voice Changer v2). Pide voz clara, fluida y natural, nada robótica, la misma en todos los videos.
- 4 videos de Instagram armados: entornos\general\abuela-rosa\videos\Video-1..4*.mp4 (copias en videos\celular). Edición: abuela-rosa\editar_video.py. Cierre de 5 s con el libro (abuela-rosa\cierre.py: img\tapa.jpg + videos\libro.mp3).
- Falta OK de Agustín del video 4. Antes de publicar, poner el link de la tienda en el perfil de Instagram.
- 3 imágenes publicitarias en abuela-rosa\creativos (creativos.py).

## Trampas
- Veo Lite: puede inventar texto en pantalla (agregar "absolutely no letters, words, lists, captions or graphics appear anywhere in the frame" y revisar cuadro por cuadro); al dar vuelta comida funde piezas (pedir que no la toque); el último medio segundo suele fundirse (recortar tras la voz). Transcribir con modelo medium (small oye mal la voz convertida).
- Una pestaña nueva de Imagen y vídeo arranca en Seedance (más caro): usar ab_vid_prep.js; ab_vid_gen.js no genera si el modelo no es Veo 3.1 Lite.
- Chrome 9445 con pestañas colgadas: se arregló SIN reiniciarlo, matando sus procesos hijos de red, almacenamiento y gráficos.
- El aviso "Te quedan pocos créditos" tapa la pantalla (ab_comun lo cierra).
