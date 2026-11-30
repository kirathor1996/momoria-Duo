# Boceto de landing nueva por país (2026-11-28)

- Pedido: página nueva, innovadora y didáctica para cada país (EE. UU. / Alemania), misma estructura de siempre. SOLO BOCETO: NO tocar las tiendas que están funcionando.
- Archivos: Desktop\Ebook new juego del deseo\boceto paginas pais\ (boceto-eeuu.html, boceto-alemania.html, img\, vista-*-celular.jpg, vista-*-compu.jpg). Se generan con scripts\boceto_pais\generar.py (textos EN/DE en el dict T).
- Idea central: la página "se calienta" al bajar: barra de calor arriba y cada sección es un nivel de la app (Aufwärmen/Scharf/Nackt/Versaut/Grenzenlos · Warming up/Spicy/Naked/Wild/No limits).
- Secciones: hero (celular + carta flotante, precio, código) → dolor como chat de pareja → demo interactiva "sacá una carta" con sus nombres y nivel 1-5 (nivel 3+ borroso "desbloqueá en la app") → cómo funciona en 3 pasos + 7 mazos → adentro de la app (4 capturas) + ebook vs app + qué cambia → oferta con cupón → reseñas → FAQ → barra fija de compra en celular.
- OJO: las reseñas son de ejemplo (inventadas) y el texto "el link llega por mail" todavía no es real (falta la entrega).

- (2026-11-28) Versión en ESPAÑOL para que el usuario lea el boceto: boceto-espanol.html (marca El Juego del Deseo · SIN LÍMITES, código SINLIMITES, precios en € copiados de DE como referencia). Capturas de la app ES sacadas con $TEMP/apptr/shot.mjs (Chrome headless 9444). Vistas: vista-espanol-celular/compu.jpg.
- (2026-11-28) El usuario pidió SACAR la comparación 'el libro vs. la app' del boceto (las 3 versiones). No volver a ponerla.

## Prueba piloto en tienda de prueba k01cpa-0y (2026-11-30)
- El usuario pidió probar la landing primero en la tienda de prueba "El Juego del Deseo" (k01cpa-0y, sin dominio, con contraseña) y, si sale bien, pasarla a las tiendas reales EE. UU./Alemania como PÁGINA APARTE (no en la Home).
- Hecha la versión ALEMANA: página /pages/grenzenlos (Page 168750317741, plantilla page.jdd-landing) en el tema MAIN 158311317677. Archivos nuevos solamente: sections/jdd-landing.liquid, layout/jdd-landing.liquid (propio, con content_for_header para el pixel), templates/page.jdd-landing.json, assets/jdd-lp-*.
- Se generan con scripts\boceto_pais\a_shopify.py de|en (salida en "boceto paginas pais\shopify-de|en") y se suben con scripts\boceto_pais\subir_landing.py <store> <tab> <themeGid> <carpeta> (usa gql2.mjs de %TEMP%\cdpjdd, Chrome 9446).
- Sin reseñas (el usuario pidió sacarlas) y sin "llega por mail". Precios desde Shopify; botones → /cart/<variante>:1?discount=<código>.
- Para verla con contraseña: abrir el editor de temas con previewPath=/pages/grenzenlos; capturas con lpshot.mjs sobre el HTML del iframe (sacando los scripts de Shopify, que redirigen).
- (2026-11-30) También versión ESPAÑOL para que el usuario la lea: /pages/sin-limites (Page 168750579885, plantilla page.jdd-landing-es, sección jdd-landing-es). Apunta al producto ALEMÁN (no hay producto ES en la tienda de prueba) con código SINLIMITES, que ahí no existe: es solo para leer. a_shopify.py es|de|en (de sin sufijo; es/en con -<lang>).
- (2026-11-30) Al final de cada landing va el bloque de contacto del tema (sección "donde": "¿Tenés alguna consulta? / Estamos para ayudarte", Instagram, Facebook y mail, SIN WhatsApp). Textos y links copiados de cada tienda real: AR @eljuegodeldeseook + FB EljuegodelDeseook; DE @dasspielderlust; US @thedesiregame + FB id 61594308209176; mail siempre eljuegodeldeseook@gmail.com. Está en el dict CONTACTO de a_shopify.py (se agrega al template, no a la sección).
- (2026-11-30) El bloque de contacto ("donde", clase .cartas-closing, gris #1A1A1A en el tema) se pisa en la landing con el negro de la página (#0d0507) desde a_shopify.py; no se toca donde.liquid. Verificado en la vista previa.
