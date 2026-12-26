# Sin Pausa: reto de 100 días para parejas (estado leído el 2026-12-24)

Chat de claude.ai "Reto de 100 días digital": https://claude.ai/chat/8ed22853-d878-4ffe-904c-f203cef1d657 (último mensaje 12/12). Reto de intimidad presentado como "experimento" (sin prometer plata ni resultados espirituales, por Meta).

Hecho (según el chat, 10/12):
- Ebook de 134 páginas + 3 bonos PDF (bitácora/tracker, 50 retos extra, guía de lenguajes del placer), cargados en Impultienda.
- Página publicada: sinpausa.impultienda.ar (cuenta squishyclubbox, 3/3 tiendas: Maplish, Cartas Navideñas, Sin Pausa). AR$ 19.990, tachado 39.990. Sin testimonios ni garantía.

Falta:
- Quedó sin contestar: cómo armar Sin Pausa para todo LATAM (hoy cobra a todos en ARS). Ya se había acordado: AR ARS 19.990, México MXN 299, resto conversión automática. Maplish ya lo resolvió con Multidivisa + Markets en la misma cuenta.
- Medios de pago, píxel de Meta, mail (hoy kirathor1996, va sinpausaoficial@gmail.com), valores de bonos escritos en pesos en la landing, revisar portada del bono 3.
- App: solo demo (guarda en el navegador). Falta Supabase + Vercel/Netlify y decidir: A regalo / B upsell ~US$14,99 (recomendado) / C producto aparte con suscripción. Código y archivos viven en ese chat, no en la PC.

Truco para leer un chat de claude.ai: abrirlo en la app de escritorio (Start-Process "claude://claude.ai/chat/<id>"), esperar ~25 s y los últimos mensajes quedan en %APPDATA%\Claude\IndexedDB (V8 + snappy).

Boceto v1 de la página LATAM (24/12, REEMPLAZADO por el v2: a Agustín le pareció muy típico de Impultienda): Desktop\Sin Pausa - boceto pagina\boceto-sin-pausa-latam.html (todo bajo la clase .sp, listo para pegar sacando lo marcado "SOLO BOCETO" y los bloques .hueco; botones a /checkout; imágenes ya están en el CDN de Impultienda). Precios de prueba: AR 19.990, MX 299 (tachado 599, sugerido), base US$ 12,90. La página publicada seguía online el 24/12: curl da 403, pero Chrome headless la abre. OJO: sinpausa.vercel.app es de OTRA empresa (sistema de ventas), no es la app. Agustín dice que la app ya está lista; no se pudo comprobar, falta el link.

Boceto v2 (26/12, esperando OK, NO publicado): Desktop\Sin Pausa - boceto pagina\v2\boceto-v2.html + img + 3 vistas PNG. Pedido de Agustín: distinto a lo típico de Impultienda, más realismo, carruseles e imágenes de la app. Tiene carrusel 3D con 6 pantallas de la app (Día 1 interactivo), carrusel de 10 fotos (una por etapa) y carrusel de páginas del ebook.
- Las pantallas de la app son una RECREACIÓN en HTML con contenido del ebook; los ítems del semáforo y los números son de ejemplo. Antes de publicar hay que cambiarlas por capturas reales (el código está en otra cuenta de claude.ai; la sesión en la nube da "not found" desde esta).
- El boceto muestra la app como INCLUIDA en el precio: falta que Agustín decida incluida / upsell.
- Fotos CC0 (Openverse: rawpixel, stocksnap, flickr), pasadas a tono cálido. Las de img/ (e01-e10, fondo-hero, fondo-fin) hay que subirlas al CDN de Impultienda; los botones van a #oferta y hay que pasarlos a /checkout.
- Faltan testimonios reales y garantía. Higgsfield (26/12): 0,9 créditos, no alcanza para generar.
- TRAMPA: al probar carruseles con varias pestañas headless a la vez, el scroll suave se congela en las de atrás; probar de a una.
