# Tiendas reales de EE. UU. y Alemania (2026-11-28)

- EE. UU.: Shopify admin `thedesiregame` (la tienda se llama "The Desire Game", en singular; tema shrine-pro-1-3-0-nulled). Alemania: dominio dasspielderlust.de, handle real del admin `na1byx-1n` (no dasspielderlust). Son tiendas EN VIVO con pedidos.
- El usuario está logueado en su Chrome normal (Profile 2), sin puerto de depuración. Para trabajar: Chrome aparte, perfil `Duo\herramientas\chrome-jdd`, puerto 9446 (ahí inicia sesión el usuario).
- Impultienda (Maplish) queda aparte: no se usa para esto. La tienda k01cpa-0y es solo de prueba.
- Precio pedido: base 19,90 (USD / EUR) + 35 % = 26,90; comparación 35,90 (ver regla nueva en tiendas-por-pais-y-precio-app.md).

## Cargado (producto ACTIVO en Tienda online, digital)
- EE. UU.: "The Desire Games No Limits" (id 9851050852406, handle the-desire-games-no-limits). Código NOLIMITS (DiscountCodeNode 1355254792246), 10 % solo ese producto, un uso por cliente.
- Alemania (EUR): "Das Spiel der Lust Grenzenlos" (id 15904498254190). Código GRENZENLOS (DiscountCodeNode 1876908343662).

## PUBLICADO EN LAS HOMES REALES (2026-11-28, OK del usuario)
- Sección jdd-nueva-coleccion + popup en el tema PUBLICADO: DE (195437068654, debajo de hero_yHpwDY) y EE. UU. (156845703222, debajo de banner_wbY6AT). Verificado en dasspielderlust.de y thedesiregame.com.
- Subida: scripts en %TEMP%\cdpjdd (subir_tema.py; guarda backup del index antes).
- Respaldos del index.json previo: "propuesta web app\backup-index-ALEMANIA-real-antes-app-2026-11-28.json" y "...EEUU-real-antes-app-2026-11-28.json". Para deshacer: subir ese archivo como templates/index.json (themeFilesUpsert).
- Las copias "PRUEBA APP ... (no publicar)" (DE 198274842990, US 160360267830) se pueden borrar.

## Mercados y ficha
- TRAMPA: las tiendas tienen mercados con LISTAS DE PRECIOS FIJOS. Un producto nuevo no muestra el precio tachado en esos mercados hasta agregarle precio fijo (priceListFixedPricesAdd). DE: hecho en "Alemania y Austria" (26,90/35,90 EUR) y "Suiza" (27,90/36,90 CHF). EE. UU.: el mercado USD no tiene lista (anda bien); falta definir precios en Inglaterra, Canadá, Australia, Nueva Zelanda e Irlanda.
- En la ficha de producto el tema (Shrine) muestra "(xxxx Reviews)" y una línea de envío "Ordered/Order Ready/Delivered": pasa en TODOS los productos, no es nuestro.
