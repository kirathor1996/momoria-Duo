# Abuela Rosa (recetario sin azúcar): página y pasos

(2026-12-30) Página publicada en nonstop.impultienda.ar (diseño aprobado por Agustín). Fuente: entornos\general\abuela-rosa\armar.py → pagina.html; publica claude-navegador\maplish\ar_publicar.js (Chrome 9445).

Orden que pidió Agustín (30/12): 1) movimiento de las tarjetas de recetas al pasar el mouse (PUBLICADO y verificado en vivo el 30/12); 2) cuando pase las imágenes de las reseñas, ponerlas; 3) armar el ebook.

(2026-12-30) Agustín pidió que el ebook tenga 365 recetas (la página todavía dice 280: cambiarla cuando esté el ebook, con su OK). Muestra A5 armada en abuela-rosa\ebook (muestra.py → muestra.html, pdf.js → muestra.pdf); falta que apruebe el formato y decida las fotos.

(2026-12-30) EBOOK TERMINADO: abuela-rosa\ebook\365-recetas-Abuela-Rosa.pdf (398 págs, 16 MB, dificultad Fácil/Media/Avanzada, foto en 28 recetas). Se rearma con python -I armar_ebook.py y node pdf_ebook.js (recetas en ebook\recetas\cap1-8.json). Unsplash corta tras ~20 búsquedas seguidas. Sigue: 2 bonos (menú 30 días y guía para reemplazar azúcar), actualizar la página (280 -> 365) y cambiar la entrega, todo lo publicable con OK.

(2026-12-30) 2 BONOS TERMINADOS en abuela-rosa\ebook: Bono-1-Menu-30-dias.pdf (8 págs, usa números de receta del ebook) y Bono-2-Guia-reemplazar-azucar.pdf (6 págs); se rearman con bonos.py y pdf_bonos.js. Falta: página 280->365, subir los 3 PDF y cambiar la entrega, quitar bonos/upsells en inglés (todo con OK).

(2026-12-30, mediodía) HECHO y verificado en nonstop.impultienda.ar: página a 365; entrega por PDF subido a la tienda (recetario + 2 bonos, sin links externos); 3er bono eliminado; barra "personas comprando" apagada (Diseño de checkout > Barra de compradores). Upsells: "Fiestas sin azúcar" US$17 (AR 19.990) y "Cocina una vez, come toda la semana" US$12 (AR 13.990), ofertas y ruleta 50% en español, embudo "Abuela Rosa · Fiestas + Semana resuelta (con ruletas)" EN PAUSA (prender día 2-3, con OK). OJO: no usar "Activar todos" (Funnel 2 y 3 viejos). Los 5 PDF están en G:\Mi unidad\la cocina de la abuela Rosa\PDF (Drive de Agustín, copia directa desde la PC). Scripts: maplish\ar_pdf.js, ar_entrega.js, ar_up_edit.js, ar_of.js.

(2026-12-30, tarde) PRECIOS VIGENTES (reemplazan los de arriba): producto principal AR$ 19.990 (tachado 59.990; USD sigue 9,9). Upsells al doble para que la ruleta 50% los deje en el precio buscado: "Fiestas" US$34 / AR$39.980 -> 19.990; "Cocina una vez" US$24 / AR$27.980 -> 13.990. Verificado en demo y página; embudo sigue en pausa.

(2026-12-30, tarde) DIRECCIÓN NUEVA: https://lacocinadelanonarosa.impultienda.ar (panel impultienda.ar/dashboard/lacocinadelanonarosa). nonstop.impultienda.ar ya da 404: lo que apunte ahí está roto. Correo de soporte: lacocinadelanonarosa@gmail.com. Verificado: página, checkout y demo de upsells con ruleta. TRAMPA: en Configuración > General hay dos "Guardar cambios" y cada bloque tiene su botón.

(2026-12-30, tarde) VIDEOS: Agustín quiere 4 para Instagram con la señora de la portada (abuela-rosa\descargas\abuela.png) cocinando y hablando, MISMA voz en todas las tomas, estilo https://vt.tiktok.com/YSJ6vc3sr6/ (recetas_carmen, 40 s, pregunta de gancho, manos cocinando, cortes de 4-6 s, subtítulos con palabras destacadas en cursiva). Sin generar todavía: pedir OK (gasta créditos de ElevenLabs).

(2026-12-30, noche) REVISIÓN antes de publicitar (en vivo, celular): página y checkout cargan, sin imágenes rotas; las 4 recetas de los videos están en el ebook. Pendiente: píxel cargado es 920973110537874 (el de Maplish; va uno nuevo), compra de prueba, bonos AR$7.990/5.990 en página vs 9.610 en checkout (total 79.210 vs tachado 59.990), botón "Muy pronto" del plan básico, estrellas en tarjetas, correo de soporte ausente en el pie.

(2026-12-30, noche) CORREGIDO y publicado con OK: bonos AR$9.610 c/u (igual que checkout), sin plan "Muy pronto" (título "LLÉVATE TODO HOY"), sin estrellas, pie con garantía 15 días y correo. Precio sigue AR$19.990 (tachado 59.990). Quedan de la revisión: píxel nuevo, cuenta publicitaria, compra de prueba, calentamiento. Respaldo previo: abuela-rosa\ref\pagina_antes_revision.html. ar_publicar.js está en C:\Users\AGUSTIN\claude-navegador\maplish; playwright-core en claude-navegador\node_modules.

(2026-12-30, noche) RESEÑAS publicadas: 5 capturas de WhatsApp que pasó Agustín (dice que son clientes a los que les dieron el recetario) en el carrusel que antes tenía los chats de muestra; título "Lo que dicen quienes ya lo probaron". Imágenes img/ar-resena1..5.webp, con el teléfono de la 5 tapado. Respaldo: ref\pagina_antes_resenas.html. TRAMPA: recetas\cap*.json no tiene todas las recetas; torta de zanahoria, pan casero y trufas salen de armar_ebook.py/muestra (verificar siempre en el PDF).

(2026-12-30, noche) DIVISAS: ya están configuradas (herencia de la tienda vieja). Checkout leído en 16 países: AR AR$19.990 por Mercado Pago; el resto convierte desde US$9,90 y muestra tarjeta en moneda local (MX 197,86; CO 33.831,73; CL 10.170; PE 34,68). HONDURAS no muestra medio de pago: dejarlo afuera. Falta si se va a LATAM: precio base (sugerido US$12,90) y redondear; el valor de los bonos no coincide entre página y checkout fuera de AR (MX 95,12 vs 118; CO 16.264 vs 20.162). Cobro real sin probar. Script de lectura: claude-navegador\maplish\ar_pagos.js [CC,CC] [ms]. Recomendado a Agustín: arrancar solo Argentina y expandir al validar (sin decidir). Pidió que la campaña arranque a las 3:00, no a las 00:00.

(2026-12-31) DECIDIDO por Agustín: la campaña arranca SOLO en Argentina; LATAM después (ajustar antes precio base, redondeo y valor de bonos, ver nota de DIVISAS). Inicio 3:00 hora Buenos Aires, ABO un conjunto por creativo, USD 5 c/u, en pausa hasta su OK.
