# Landing nueva por país (boceto 2026-11-28, prueba 2026-11-30)

- Pedido: página nueva, innovadora y didáctica por país, misma estructura de siempre. NO tocar las tiendas que están funcionando.
- Bocetos: Desktop\Ebook new juego del deseo\boceto paginas pais\ (boceto-eeuu.html, boceto-alemania.html, boceto-espanol.html, img\, vistas). Generador: scripts\boceto_pais\generar.py (textos en el dict T).
- Idea central: la página "se calienta" al bajar: barra de calor arriba y cada sección es un nivel de la app (Aufwärmen/Scharf/Nackt/Versaut/Grenzenlos · Warming up/Spicy/Naked/Wild/No limits).
- Secciones: hero (celular + carta flotante, precio, código) → dolor como chat de pareja → demo "sacá una carta" con sus nombres y nivel 1-5 (nivel 3+ borroso) → cómo funciona en 3 pasos + 7 mazos → adentro de la app (4 capturas) + qué cambia → oferta con cupón → FAQ → barra fija de compra en celular.
- El usuario pidió SACAR (no volver a poner): la comparación "el libro vs. la app" y las reseñas. Tampoco prometer "el link llega por mail" (falta la entrega) ni "botón de pánico" (las apps publicadas solo tienen PIN).

## Prueba en la tienda k01cpa-0y
- Primero en la tienda de prueba "El Juego del Deseo" (sin dominio, con contraseña) y, si sale bien, a las tiendas reales como PÁGINA APARTE (no en la Home).
- Versión alemana: /pages/grenzenlos (Page 168750317741, plantilla page.jdd-landing), tema MAIN 158311317677. Solo archivos nuevos: sections/jdd-landing.liquid, layout/jdd-landing.liquid (con content_for_header para el pixel), templates/page.jdd-landing.json, assets/jdd-lp-*.
- Se generan con scripts\boceto_pais\a_shopify.py <clave> [handle] (salida en "boceto paginas pais\shopify-<clave>"; de sin sufijo, es/en con -<lang>) y se suben con subir_landing.py <store> <tab> <themeGid> <carpeta> (usa gql2.mjs de %TEMP%\cdpjdd, Chrome 9446).
- UNA PÁGINA POR PAÍS para que el usuario las controle: es=AR /pages/sin-limites, de /grenzenlos, en /no-limits, br /sem-limites, ro /fara-limite, it /senza-limiti, fr /sans-limites, latam /sin-limites-latam, mx /sin-limites-mexico, co /sin-limites-colombia, esp /sin-limites-espana. Títulos "[Prueba] País · …". Todas apuntan al producto alemán (único en la tienda de prueba); precios aplicados como texto en settings (ver tiendas-por-pais-y-precio-app.md); botones → /cart/<variante>:1?discount=<código>.
- Códigos propuestos (NO existen todavía): SEMLIMITES, FARALIMITE, SENZALIMITI, SANSLIMITES; hispanos SINLIMITES.
- Textos en scripts\boceto_pais\textos\<clave>.py (D + CONTACTO; mx/co usan latam con otros nombres).
- Al final va el bloque de contacto del tema (sección "donde": Instagram, Facebook y mail, SIN WhatsApp): AR @eljuegodeldeseook + FB EljuegodelDeseook; DE @dasspielderlust; US @thedesiregame + FB id 61594308209176; mail siempre eljuegodeldeseook@gmail.com; hispanos usan las de El Juego del Deseo; br/ro/it/fr solo mail (faltan sus cuentas). Dict CONTACTO de a_shopify.py (va al template). El gris #1A1A1A (.cartas-closing) se pisa con #0d0507 desde a_shopify.py; no tocar donde.liquid.
- Ver con contraseña: editor de temas con previewPath=/pages/<handle>; capturas con lpshot.mjs sobre el HTML del iframe (sacando los scripts de Shopify, que redirigen).
- Capturas de la app desde los Netlify con %TEMP%\netshots\shot_net.mjs (Chrome headless 9447, bloqueando el cartel de Netlify); de/en conservan las viejas. Portadas br/ro/it/fr: scripts\portada_producto_pais.py. Vistas: "boceto paginas pais\paginas-por-pais\".
