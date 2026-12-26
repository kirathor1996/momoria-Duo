# Sin Pausa: grupos de países, divisas y páginas (2026-12-26)

Agustín quiere pautar en todo LATAM, EE.UU., Alemania, España y países cercanos. Grupos y precios con OK de Agustín (26/12):
- G1 Argentina: ARS 19.990, upsell 45.000. G2 LATAM (MXN 299 fijo, resto conversión desde US$ 12,90), upsell US$ 29. G3 EE.UU. hispano + Puerto Rico: US$ 19, upsell 29. G4 España: 19 EUR, upsell 29, sin tachado. G5 Alemania + Austria + Suiza: 19 EUR / 19 CHF, upsell 29, en alemán, recién con la oferta validada.
- Páginas en la MISMA tienda (Diseño de tienda > Páginas > Nueva página, ruta propia): principal = LATAM y EE.UU.; /es = España; /de = alemán. Falta comprobar que {{price}} y /checkout tomen el market en una página extra.
- CARGADO el 26/12 en Sin Pausa: Multidivisa + Markets (15). Fijos: AR 19.990/39.990, EUR 19 (10 países), CHF 19, EE.UU.+PR US$ 19/38, MXN 299/599; resto conversión desde US$ 12,90/25,90; bonos valor 5,90/5,90/7,90. En EUR y CHF el "original" es igual al precio para no mostrar tachado. Verificado en /checkout?country= AR ES DE CH US MX EC CO. El checkout se traduce solo por país (alemán en DE/CH, inglés en US).
- Cobros copiados de Maplish (Mercado Pago seller 252085739 + Impul Pay) y píxel 920973110537874 con token: decisión de Agustín. Correo de soporte: sinpausaoficiall@gmail.com (ya estaba cargado; dijo "el mismo").
- PUBLICADA sinpausa.impultienda.ar/es (página extra, título y descripción propios); {{price}} y /checkout toman el país. En los anuncios de España usar esa URL. Fuente: Desktop\Sin Pausa - paginas por pais\_fuentes\pagina_es_impultienda.html.
- Maplish y Cartas Navideñas: solo se agregaron los markets Zona euro y Suiza (conversión automática).
- PENDIENTE URGENTE: la tienda YA PUEDE COBRAR y la app no se entrega (el email de entrega no trae campos para editar). El checkout muestra "X personas están comprando" y "Garantía 7 días" por defecto: sin decidir.
- Plan Pro alcanza (3 tiendas, 3 bonos y 2 upsells por tienda; primer cobro 03/01/2027). Max haría falta para más upsells.
- Scripts (claude-navegador/maplish): sp_markets.js (crea markets), sp_pmk.js (precio por market), sp_precio.js (precio base), sp_chk.js (lee checkout por país), sp_pag2.js (carga página extra). Al pasar a Multidivisa los precios NO se convierten: corregir la base enseguida.
- Curso: validar en un mercado y después expandir (M05 regla 6); España le dio ROAS 0,24 y propuso creativos con tono español (M16-004); upsells recién al 2do/3er día, no salir a testear con ellos (M12-001); 1 CBO, 1 conjunto, 5-10 anuncios, 2-3 tickets/día, mínimo 3 días (M13-001). El curso no dice cómo agrupar países.
- UE: IVA digital desde la primera venta para vendedores de afuera; preguntar a Impultienda si Impul Pay lo liquida.
