# Sin Pausa: grupos de países, divisas, tienda y entrega (2026-12-28)

Agustín quiere pautar en todo LATAM, EE.UU., Alemania, España y países cercanos. Grupos: G1 Argentina, G2 LATAM, G3 EE.UU. hispano + Puerto Rico, G4 España, G5 Alemania + Austria + Suiza (en alemán, recién con la oferta validada).

## Precios (decisión de Agustín, 28/12)
- Argentina AR$ 19.990 (tachado 39.990); EE.UU.+PR US$ 19,90 (tachado 38); Zona euro 19,90 EUR (sin tachado: el "original" es igual al precio).
- Sin cambiar, preguntado: base LATAM US$ 12,90 (tachado 25,90; la pagan en dólares Ecuador, Panamá y El Salvador), México MXN 299/599, Suiza CHF 19.
- Upsells: base US$ 29/55, AR$ 45.000/85.000 (test de upsells caros), EUR y CHF 29. Bonos valor 5,90/5,90/7,90.
- Multidivisa + Markets (15), verificado en /checkout?country= AR ES DE CH US MX EC CO. El checkout se traduce solo por país. Maplish y Cartas Navideñas: solo se agregaron los markets Zona euro y Suiza.

## Tienda
- Páginas en la MISMA tienda (Diseño de tienda > Páginas > Nueva página): principal = LATAM y EE.UU.; /es = España (PUBLICADA, {{price}} y /checkout toman el país; usar esa URL en anuncios de España; fuente Desktop\Sin Pausa - paginas por pais\_fuentes\pagina_es_impultienda.html); /de = alemán (pendiente).
- Cobros copiados de Maplish (Mercado Pago seller 252085739 + Impul Pay) y píxel 920973110537874 con token: decisión de Agustín. Correo de soporte: sinpausaoficial@gmail.com.
- Medios de pago en los 16 países (sp_pagos.js): Argentina solo Mercado Pago (verificado, sin dólares); los otros 14 Impul Pay (Whop) con tarjeta en moneda local, México además OXXO y SPEI. HONDURAS NO MUESTRA NINGÚN MEDIO DE PAGO: sacado de la campaña con OK (quedan 15); para volver a sumarlo, probar antes su market en USD. Cobro real sin probar.
- Píxel verificado (sp_pixel.js): PageView en / y /es e InitiateCheckout; Purchase SIN probar. Curso M14-006: producto nuevo = otra cuenta publicitaria y otro píxel; avisado a Agustín, sin decidir.
- Checkout: cartel "X personas están comprando" APAGADO el 31/12 (OK de Agustín; sp_barra.js). "Garantía 7 días" sigue visible. Precios fijos redondeados el 31/12 (precio/tachado): CO 43.900/87.900, CL 12.990/25.990, PE 44,90/89,90, UY 529/1.059, PY 79.900/159.900, BO 149/299, GT 99/199, CR 5.700/11.500, DO 789/1.590. Verificar con sp_verprecio.js.
- Plan Pro alcanza (3 tiendas, 3 bonos y 2 upsells por tienda; primer cobro 03/01/2027). Max haría falta para más upsells.

## Entrega y upsells
- Links externos: principal -> sinpausa-app.netlify.app, los 3 bonos -> carpeta Bonos (pública) folders/1y_s0hYhvgIlXiMmKW87qL0kyaj13kcS0, con los bonos (Bono 1 con acceso a la app) y el ebook de 134 págs. TRAMPA: el link externo REEMPLAZA al PDF. NO confundir con "3 - Bonos de regalo", que es de Maplish.
- Drive: sinpausaoficial@gmail.com (UNA "l"), sesión en el Chrome 9445 (drive/u/1).
- UPSELLS Y RULETA CARGADOS, funnel ACTIVO desde el 31/12/2026 (OK de Agustín; cobro real de un upsell sin probar). Funnel "Disparar siempre" 1ab9176e-aa02-461b-ae2d-379ae9436337: A Dos Oídos (0 %) -> si rechaza ruleta 50 % -> Hotel (0 %) -> si rechaza ruleta 50 %. HTML: _fuentes\oferta1_final.html, oferta2_final.html, ruleta_impultienda.html. Demo OK (AR 45.000/22.500, ES 29 EUR, MX 575,98 MXN). Con descuento 0 el tachado 85.000 no se muestra.
- Drive de upsells (públicos, lector): Upsell 1 folders/1bb3uEg4sLk44OWp1U0YdN_Y4IGU3uFSt (10 mp3), Upsell 2 folders/1hXfTj7jO1owj62_gLUJYCqx6JSFMZkzA (PDF + 4 mp3).

## Idioma y curso
- PDF casi todo neutro; quedan palabras en voseo (test de lenguajes en principal y bono 3, "imprimí/pegá/completá" en bono 1). Pasar a neutro antes de vender fuera de Argentina.
- Curso: validar en un mercado y después expandir (M05 regla 6); España le dio ROAS 0,24 y propuso creativos con tono español (M16-004); 1 CBO, 1 conjunto, 5-10 anuncios, 2-3 tickets/día, mínimo 3 días (M13-001); modelar los 5 anuncios con más días y duplicados del competidor y 20-30 anuncios antes de descartar (M10-001). No dice cómo agrupar países.
- UE: IVA digital desde la primera venta; preguntar a Impultienda si Impul Pay lo liquida.

## Scripts (claude-navegador/maplish)
sp_markets.js, sp_pmk.js (precio por market), sp_precio.js (precio base), sp_chk.js (checkout por país), sp_pag2.js (página extra), sp_pagos.js, sp_pixel.js, sp_baja.js <0-3> <salida> (baja PDF; DE A UNO), sp_sube.js <folderId> <cuenta> <archivos>, sp_entrega.js, sp_alta, sp_solo, sp_link, sp_rec, sp_tapa, sp_of, sp_con, sp_demo, sp_comp. Al pasar a Multidivisa los precios NO se convierten: corregir la base enseguida.
