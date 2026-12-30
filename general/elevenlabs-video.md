# ElevenLabs: cuenta paga para voz y video (2026-12-30)

Agustín paga ElevenLabs (entra con su Google). La sesión está abierta en Chrome 9445 (chrome-maplish). Plan Creator, 131.000 créditos/mes, el 30/12 quedaban ~52.700, renueva 6/1/2027. En Imagen y vídeo está Veo 3.1 Lite (el modelo del curso): clip 9:16 720p 8 s con audio, alcanzaban 21. Generar gasta créditos: pedir OK. Script de lectura: claude-navegador\maplish\ar_eleven_ver.js.

(2026-12-30) FLUJO PROBADO (scripts claude-navegador\maplish): ab_img.js prompt.txt (imagen 9:16 con la abuela de referencia) -> ab_bajar.js -> ab_vid_prep.js imagen prompt.txt -> ab_vid_gen.js -> ab_vid_hd.js (el src del historial es 480p; el original 720p sale con "Descargar") -> ab_vc.js salida.mp3 "Voz" entrada.mp3 (Voice Changer v2, mantiene tiempos y labios) -> ffmpeg. Veo 3.1 Lite dijo la frase en español exacta. Salidas en entornos\general\abuela-rosa\videos. Voces en prueba: A Grandma Aurora, B Luisa, C Grandma Titina (falta que Agustín elija).

(2026-12-30, noche) Agustín DESCARTÓ las voces A Grandma Aurora, B Luisa y C Grandma Titina. Segunda tanda enviada: D Gabriela, E Azu, F Gabiyoya (mexicanas maduras) y "original" (la voz que generó Veo, sin convertir). Falta que elija. Pide: voz clara, fluida y natural, nada robótica, la misma en todos los videos. Buscador de voces: ab_voces2.js.
