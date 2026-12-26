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

Boceto v1 de la página LATAM (24/12, REEMPLAZADO por el v2: a Agustín le pareció muy típico de Impultienda): Desktop\Sin Pausa - boceto pagina\boceto-sin-pausa-latam.html (todo bajo la clase .sp, listo para pegar sacando lo marcado "SOLO BOCETO" y los bloques .hueco; botones a /checkout; imágenes ya están en el CDN de Impultienda). Precios de prueba: AR 19.990, MX 299 (tachado 599, sugerido), base US$ 12,90. La página publicada seguía online el 24/12: curl da 403, pero Chrome headless la abre. OJO: sinpausa.vercel.app es de OTRA empresa (sistema de ventas), no es la app. Link real de la app: ver APP abajo.

Boceto v2 (26/12, PUBLICADO ese mismo día, ver abajo): Desktop\Sin Pausa - boceto pagina\v2\boceto-v2.html + img + 3 vistas PNG. Pedido de Agustín: distinto a lo típico de Impultienda, más realismo, carruseles e imágenes de la app. Tiene carrusel 3D con 6 pantallas de la app (Día 1 interactivo), carrusel de 10 fotos (una por etapa) y carrusel de páginas del ebook.
- Las pantallas de la app son una RECREACIÓN en HTML con contenido del ebook; los ítems del semáforo y los números son de ejemplo. Antes de publicar hay que cambiarlas por capturas reales (el código está en otra cuenta de claude.ai; la sesión en la nube da "not found" desde esta).
- DECIDIDO (26/12): la app va INCLUIDA con los 3 bonos en el precio.
- Fotos CC0 (Openverse: rawpixel, stocksnap, flickr), pasadas a tono cálido. Las de img/ (e01-e10, fondo-hero, fondo-fin) ya están en el CDN de Impultienda (Recursos).
- Faltan testimonios reales y garantía. Higgsfield (26/12): 0,9 créditos, no alcanza para generar.
- TRAMPA: al probar carruseles con varias pestañas headless a la vez, el scroll suave se congela en las de atrás; probar de a una.

PUBLICADA (26/12) en sinpausa.impultienda.ar con OK de Agustín: fuente v2\pagina-final-impultienda.html (precio con {{price}}, botones a /checkout, "Pantallas ilustrativas" bajo el carrusel). Respaldo de la anterior: Desktop\Sin Pausa - boceto pagina\respaldo-pagina-publicada-2026-12-26.html. Favicon cargado (v2\favicon-sin-pausa.png). Verificada en celular y PC.
- (ACTUALIZADO 26/12 tarde: cobros, píxel, divisas y página /es ya cargados, ver sin-pausa-paises-y-paginas.md) ESTADO TIENDA a la mañana: 0 ventas, SIN medio de cobro conectado (Configuración > Pagos; hay "Copiar de otra tienda"), remitente todavía kirathor1996. La app NO figura como entregable: hay que cargar cómo se entrega ANTES de activar pagos. El checkout trae por defecto "Garantía 7 días" y "X personas están comprando": revisar. Prueba Pro: quedaban 9 días, después cobra sola. Cupo upsells 0/2.
- Pedido 26/12: 2 upsells ORIGINALES a AR$ 25.999 (eligió A Dos Oídos y Hotel Sin Pausa, ver UPSELLS) y después ruleta de descuentos como Maplish (= downsell post-compra con HTML propio, POSTCOMPRA_MAPLISH\ruleta_downsell.html, ver marca-maplish.md). Curso M12: front 27 -> 1er upsell 37; front 19 -> 29; downsell ruleta ~50 %.
- Dashboard por CDP: /dashboard/sinpausa/... en el Chrome 9445, abrir pestaña nueva. curl a la tienda da Cloudflare; Chrome headless sí la abre.

UPSELLS (26/12), en Desktop\Sin Pausa - upsells (NO cargados en Impultienda, esperan OK):
- 1 "A Dos Oídos": audio estéreo, un auricular cada uno, cada oído oye instrucciones distintas (izq. es-MX-Dalia, der. es-MX-Jorge, edge-tts; música sintetizada propia). VOZ APROBADA por Agustín (26/12). Las 10 noches GRABADAS (7 a 10 min cada una; guiones2.py + grabar.py; la 5 lleva un pulso distinto por oído) y el video de muestra.
- 2 "Hotel Sin Pausa": TERMINADO, PDF 15 págs + 4 audios de recepción.
- Fuentes en _fuentes: guiones.py + audio.py (audios), video.py, hotel.py (PDF y tapas), ofertas.py (oferta1/2_impultienda.html con {price}, {first-name}, data-pp-accept/decline; falta reemplazar VIDEO, POSTER, HOJAS e IMGxxx por URLs del CDN), cr.mjs (PDF/PNG con Chrome headless).
APP: https://sinpausa-app.netlify.app (link de Agustín, 26/12). Recorrida: registro, reglas, tests, Día 1, progreso, semáforo, retos, planificador andan. Modo "gift": acceso hasta 2099. PENDIENTE: guarda todo en localStorage (los dos en el MISMO celular, sin recuperación ni sincronización); #/planes sigue accesible con planes de US$ 39,99-89,99 sin link de pago; cualquiera con el link entra sin comprar; textos en voseo.
ENTREGA: Agustín quiere bonos y upsells en el Drive de un correo nuevo que escribió "sinpusaoficiall@gmail.com" (confirmar: la app dice sinpausaoficial@gmail.com). El 26/12 no estaba abierto en ningún navegador de la PC.
- Revisado de nuevo el 26/12: el correo de Sin Pausa sigue sin sesión en la PC (9445 = maplish.oficial; 9222 = kirathor1996, eljuegodeldeseook, squishyclubbox; el conector de Drive = kirathor1996). NO subir a esas cuentas. Archivos de cliente listos en Desktop\Sin Pausa - upsells\Para subir al Drive (completos: 10 noches + Hotel). Falta que Agustín inicie sesión en el Chrome 9445.
RULETA (26/12), hecha y probada en local, NO cargada en Impultienda: Desktop\Sin Pausa - upsells\_fuentes\ruleta_impultienda.html (generador ruleta.py, prueba ruleta_prueba.mjs). Una sola plantilla para los 2 upsells: usa {product-title}, {product-image}, {compare}, {price}, {savings}, {discount}, {first-name}. Siempre cae en {discount} (50 %: 45.000 -> 22.500). Va como downsell con HTML propio, un funnel por upsell. Vistas: "Ver ruleta 1/2 - ....html" y "Vista ruleta.png". Esta PC tiene las animaciones de Windows apagadas (prefers-reduced-motion): ahí gira corto (2,2 s); en el resto, 5,2 s.
- Agustín sube él mismo los upsells al Drive (26/12). Para cargar ofertas + ruleta faltan los links de esas carpetas.
PRECIOS UPSELLS (decisión de Agustín, 26/12, reemplaza los 25.999): test de upsells caros, AR$ 45.000 cada uno, tachado 85.000; ruleta 50 % = 22.500. Aplicado en ofertas.py y ruleta.py (vistas); en Impultienda NO cargado. Ofertas usan {compare}: al cargar, verificar en la demo que muestre 85.000 en el upsell y 45.000 en la ruleta.
