# Sin Pausa: reto de 100 días para parejas (producto, página, app y archivos)

Chat de claude.ai "Reto de 100 días digital": https://claude.ai/chat/8ed22853-d878-4ffe-904c-f203cef1d657. Reto de intimidad presentado como "experimento" (sin prometer plata ni resultados espirituales, por Meta).

- Ebook de 134 páginas + 3 bonos PDF (bitácora/tracker, 50 retos extra, guía de lenguajes del placer). La app va INCLUIDA con los 3 bonos en el precio (decidido 26/12).
- Tienda, precios, cobros, entrega, Drive y embudo: ver sin-pausa-paises-y-paginas.md. Campaña y creativos: ver sin-pausa-creativos-estaticos.md.

## Página (PUBLICADA 26/12 en sinpausa.impultienda.ar, cuenta squishyclubbox)
- Fuente: Desktop\Sin Pausa - boceto pagina\v2\pagina-final-impultienda.html. Respaldo de la anterior: ...\respaldo-pagina-publicada-2026-12-26.html. Sin testimonios ni garantía propia.
- Las pantallas de la app del carrusel son una RECREACIÓN en HTML ("Pantallas ilustrativas"); falta cambiarlas por capturas reales.
- Fotos CC0 (Openverse: rawpixel, stocksnap, flickr), ya en el CDN de Impultienda.
- TRAMPAS: al probar carruseles con varias pestañas headless el scroll suave se congela en las de atrás. curl a la tienda da Cloudflare; Chrome headless sí la abre. sinpausa.vercel.app es de OTRA empresa.

## App
https://sinpausa-app.netlify.app (link de Agustín). Registro, reglas, tests, Día 1, progreso, semáforo, retos y planificador andan. Modo "gift": acceso hasta 2099. PENDIENTE: guarda todo en localStorage (los dos en el MISMO celular, sin recuperación ni sincronización); #/planes sigue accesible con planes de US$ 39,99-89,99 sin link de pago; cualquiera con el link entra sin comprar; textos en voseo.

## Upsells y ruleta (Desktop\Sin Pausa - upsells)
- "A Dos Oídos": audio estéreo, un auricular cada uno (izq. es-MX-Dalia, der. es-MX-Jorge, edge-tts; música propia). Voz APROBADA por Agustín. 10 noches grabadas (7 a 10 min; guiones2.py + grabar.py) y video de muestra.
- "Hotel Sin Pausa": PDF 15 págs + 4 audios de recepción.
- Fuentes en _fuentes: guiones.py + audio.py, video.py, hotel.py, ofertas.py, ruleta.py (prueba ruleta_prueba.mjs), cr.mjs.
- La ruleta usa una sola plantilla ({product-title}, {compare}, {price}, {discount}, etc.). Esta PC tiene las animaciones de Windows apagadas: acá gira corto (2,2 s); en el resto, 5,2 s.

## Truco
Para leer un chat de claude.ai: Start-Process "claude://claude.ai/chat/<id>", esperar ~25 s y los últimos mensajes quedan en %APPDATA%\Claude\IndexedDB (V8 + snappy).
