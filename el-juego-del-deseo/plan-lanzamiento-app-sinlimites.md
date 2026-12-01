# Lanzamiento de la app: reglas, pruebas en Shopify y maqueta AR

## Reglas
- Código de descuento: 10 % solo la app, se escribe en el checkout (SINLIMITES en español, NOLIMITS en EE. UU., GRENZENLOS en Alemania).
- Precio: precio del juego del país + 35 % (detalle en tiendas-por-pais-y-precio-app.md).
- REGLA: la página NO se modifica; solo se agrega la sección jdd-nueva-coleccion y el código de descuento. No hacer nada en las tiendas sin el OK del usuario.
- REGLA (2026-11-26): en cada país el PRODUCTO va traducido: nombre, descripción, imagen (portada con textos traducidos) y textos de la sección/popup. En español el nombre es solo "Juego del deseo Sin límites", sin agregados (nada de "App 18+" ni guiones).
- (2026-11-26) MARCA por país, también en las imágenes (logo de arriba y pantalla del celular): AR "El Juego del Deseo", DE "Das Spiel der Lust" (producto "Das Spiel der Lust Grenzenlos"; nunca "Spiel der Begierde"), EE. UU. "The Desire Games" (producto "The Desire Games No Limits"). Nunca dejar "El Juego del Deseo" en material de otro país.

## Estado
- Prueba AR (SINLIMITES, $26.990 / $39.990) aprobada y borrada. EE. UU. y Alemania: publicadas en las tiendas reales el 28-11 (ver tiendas-eeuu-alemania.md).
- Tienda de prueba k01cpa-0y (moneda USD): última carga el 26-11 = versión alemana (id 15484910469293, handle das-spiel-der-lust-grenzenlos, variante 68458412671149, código GRENZENLOS id 1542231621805).

## Cómo se hizo
- GraphQL del admin desde la pestaña logueada del Chrome 9445 (fetch a /api/shopify/k01cpa-0y?operation=X con el x-csrf-token del HTML). Scripts en %TEMP%\cdpjdd (payloads de la versión alemana: ql1-ql5). Subida de imagen: stagedUploadsCreate + curl --form-string. La tienda tiene contraseña: para ver la home, usar el editor de temas.
- TRAMPA: themeFilesUpsert rechaza index.json si alguna sección apunta a un archivo que no existe.
- Sección sections/jdd-nueva-coleccion.liquid (key jdd_nueva_coleccion). Archivos en "propuesta web app": jdd-nueva-coleccion.liquid (ES), -alemania-de.liquid (DE), -eeuu-en.liquid (EN). Respaldos de la home de prueba: backup-index-antes-de-seccion-2026-11-26.json y backup-index-version-alemana-2026-11-26.json.
- Portadas en "portada producto app": portada-1x1-v1.png (ES), portada-alemania-das-spiel-der-lust.png (DE), portada-eeuu-the-desire-games.png (EN). Scripts scripts/portada_producto(_de|_en).py; capturas traducidas en %TEMP%\apptest\hd_de / hd_en (textos reemplazados en el DOM vía run3.mjs).

## Maqueta para eljuegodeldeseo.com (AR, 2026-11-26)
- La home es una landing de un solo producto (tema Shrine PRO: hero oferta, dolor, mazos, qué vas a lograr, producto, bonos, FAQ, reseñas, dónde), sin menú ni header; solo 1 colección (frontpage). Compra por /cart/add (variantes Digital 52277098709287 y Física 52277093564711).
- Propuestas: sección "Colección Sin Límites" entre Bonos y FAQ (Custom liquid), o sumar la app como 5º upsell (primero) del carrito lateral, que ya tiene Kamasutra, 100 Juegos, De Cero a Mil y Cofre (cero cambio de estructura). Para anuncios: página de producto propia, sin tocar la home.
- Archivos (solo maqueta, no se subió nada): Desktop\Ebook new juego del deseo\propuesta web app\ (seccion-nueva.html, carrito-con-app.png, PNG celular/compu, codigo-nueva-coleccion-y-popup.txt).
