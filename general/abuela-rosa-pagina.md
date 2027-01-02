# Abuela Rosa (recetario sin azúcar): página y pasos

(estado al 2026-12-31) Tienda: https://lacocinadelanonarosa.impultienda.ar (panel impultienda.ar/dashboard/lacocinadelanonarosa). nonstop.impultienda.ar ya da 404: lo que apunte ahí está roto. Correo de soporte: lacocinadelanonarosa@gmail.com. Diseño aprobado por Agustín. Fuente: entornos\general\abuela-rosa\armar.py → pagina.html. TRAMPA: en Configuración > General hay dos "Guardar cambios" y cada bloque tiene su botón.

## Productos y precios
- Principal AR$ 19.990 (tachado 59.990; USD 9,9). Bonos AR$9.610 c/u (igual en página y checkout). Garantía 15 días en el pie, sin plan "Muy pronto" ni estrellas. Barra "personas comprando" apagada.
- Entrega por PDF subido a la tienda (recetario + 2 bonos, sin links externos).
- Upsell "Fiestas sin azúcar" US$34 / AR$39.980, con ruleta 50 % queda en 19.990. Embudo EN PAUSA (prender día 2-3, con OK), solo tiene "Fiestas" + ruleta. OJO: no usar "Activar todos" (Funnel 2 y 3 viejos).
- ORDER BUMP "Helados y postres helados sin azúcar" en el checkout a AR$6.999 (US$3,49 base); total con él 26.989. Verificado en vivo (celular y compu). Ocupa el lugar (mismo id) de "Cocina una vez", que ya NO está en la tienda ni en el embudo (PDF viejo en abuela-rosa\ebook\Upsell-2-Cocina-una-vez.pdf). Plan: 2/2 upsells. Respaldo de ofertas y diseño: abuela-rosa\ref\respaldo_bump\red.json.
- La tarjeta del bump trae sola un reloj "La oferta expira en..." que pone Impultienda.
- El curso dice sumar el bump a los 3-4 días: si llega gente al checkout y no compra, es lo primero a sacar (activar "Disponible solo en post-compra" en el producto).
- Diseño de checkout: Aurora (interno "perfectpay"), botón/precios/barra #2b6655, fondo #fffdf6. TRAMPA: el sello de garantía de Impultienda dice 7 días y la página promete 15; no activarlo así.

## Archivos
- Ebook: abuela-rosa\ebook\365-recetas-Abuela-Rosa.pdf (398 págs, 16 MB, foto en 28 recetas). Se rearma con python -I armar_ebook.py y node pdf_ebook.js (recetas en ebook\recetas\cap1-8.json). Unsplash corta tras ~20 búsquedas seguidas.
- Bonos: Bono-1-Menu-30-dias.pdf (8 págs, usa números de receta del ebook) y Bono-2-Guia-reemplazar-azucar.pdf (6 págs); bonos.py y pdf_bonos.js. Bump: Bump-Helados-sin-azucar.pdf (48 págs; helados_datos.py -> bump.py -> pdf_bump.js).
- TRAMPA: recetas\cap*.json no tiene todas las recetas; torta de zanahoria, pan casero y trufas salen de armar_ebook.py/muestra (verificar siempre en el PDF).
- Drive de Agustín: G:\Mi unidad\la cocina de la abuela Rosa\PDF (todos los PDF) y ...\Productos para Impultienda (1 principal + 2 bonos, 2 post compra = Fiestas, 3 agregado del checkout = Helados), SOLO los PDF (Agustín no quiso tapas ni textos ahí; los textos están en abuela-rosa\datos_productos). Son copias: si cambia un PDF o precio, actualizarlas.

## Página publicada
- RESEÑAS: 5 capturas de WhatsApp que pasó Agustín (dice que son clientes a los que les dieron el recetario) en el carrusel, título "Lo que dicen quienes ya lo probaron". Imágenes img/ar-resena1..5.webp, con el teléfono de la 5 tapado.
- CONTADOR: 10 min en la barra verde, por visitante (localStorage ar_oferta_fin); al vencer se oculta y queda el texto. El precio NO cambia.
- Publicar con claude-navegador\maplish\ar_publicar_seguro.js (Chrome 9445): frena si la página en vivo no coincide con abuela-rosa\ref\pagina_antes_contador.html (actualizar esa referencia antes de cada publicación). Prueba en vivo: ar_reloj_ver.js. playwright-core en claude-navegador\node_modules.

## Divisas y países
- Ya configuradas (herencia de la tienda vieja). AR AR$19.990 por Mercado Pago; el resto convierte desde US$9,90 y muestra tarjeta en moneda local (MX 197,86; CO 33.831,73; CL 10.170; PE 34,68). HONDURAS no muestra medio de pago: dejarlo afuera. Cobro real sin probar. Lectura: claude-navegador\maplish\ar_pagos.js [CC,CC] [ms].
- DECIDIDO por Agustín: la campaña arranca SOLO en Argentina; LATAM después. Antes de LATAM: precio base (sugerido US$12,90), redondear y corregir el valor de bonos, que no coincide entre página y checkout fuera de AR (MX 95,12 vs 118; CO 16.264 vs 20.162).

## Scripts (claude-navegador\maplish)
ar_bump_prod.js (datos/pdf/mostrar), ar_chk_guardar.js, ar_bump_vivo.js (prueba en vivo, solo lectura), ar_pdf.js, ar_entrega.js, ar_up_edit.js, ar_of.js.

## Pendiente
- Compra de prueba real que incluya helados (entrega de los 4 PDF) y calentamiento.
- Videos para Instagram: ver elevenlabs-video.md. Agustín los quiere con la señora de la portada (abuela-rosa\descargas\abuela.png), MISMA voz en todas las tomas, estilo https://vt.tiktok.com/YSJ6vc3sr6/ (recetas_carmen).
- (2026-12-31) FAVICON cambiado y verificado en página y checkout: cara de la Abuela Rosa en círculo verde (abuela-rosa\img\favicon.png). Antes estaba el de Nonstop (respaldo: ref\favicon_anterior.png). Se carga con claude-navegador\maplish\ar_favicon.js <png>.
- (2027-01-02) PÁGINA NUEVA ARMADA, SIN PUBLICAR (falta OK de Agustín): abuela-rosa\parche_0201.py → armar_nueva.py → pagina_nueva.html. Cambios: título "Volvé a comer torta, pan y postres, sin azúcar agregada", bloque "¿Te suena conocido?", oferta después de reseñas y bonos (precio en celular a 3.525 px; antes ~6.500), botón de portada a #oferta, sin recetas repetidas ni "perfecto para ti si", voseo. Prueba local: ref\ver_nueva.js (capturas en ref\rev0201). PARA PUBLICAR: copiar ref\pagina_en_vivo_0201.html sobre ref\pagina_antes_contador.html, pagina_nueva.html sobre pagina.html (y armar_nueva.py sobre armar.py, cambiando la salida a pagina.html) y correr ar_publicar_seguro.js. Volver atrás: ref\pagina_en_vivo_0201.html. OJO LATAM: quedó en voseo, hace falta versión neutra. Las 5 imágenes v3 YA tienen OK; van después de publicar la página.
