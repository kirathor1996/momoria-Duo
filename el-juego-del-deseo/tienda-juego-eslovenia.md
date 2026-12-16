# Tienda del juego en Eslovenia (Impultienda) — 2026-12-14

- Tienda nueva cc8747fe-bb4f-49b2-812a-be66193e4044, https://thedesiregame-si.impultienda.ar, nombre "Igra poželenja". Se hizo con la copia COMÚN de Impultienda (duplicate-store action:'copy' {sourceStoreId, name, slug, currency}), que NO gasta tokens ni traduce. Fuente: la tienda de Bulgaria (bad5be18), que ya tenía todas las correcciones.
- Landing traducida a mano al esloveno (pareja en dual: "prenesita", "vajin"). Archivos y scripts en %TEMP%\jdd_imp\si (tr_sl.py = textos y reseñas, landing_sl_final.html). Respaldo: %TEMP%\jdd_imp\backup_landing_juego_si_antes_traduccion_2026-12-14.json.
- Imágenes rehechas desde los originales en inglés de TDG (imgfix.py + mk_principal/mk_b1/mk_b2/mk_b3.py; banners con scripts\banner_si.py; mockup Tematski večeri en si\tn). Kamasutra, 100 iger, Od nič do tisoč y el mockup de la app salen de la tienda de la app SI (f712bf02).
- Botón de la app y popup: código BREZMEJA, link a eljuegodeldeseo-sinlimites-si. Video y póster de la app: en inglés (igual que BG).
- Mercado EUR "SI" (país SI): juego 18,99 € tachado 36,99 €, upsells con los mismos precios que BG. language='sl', markets_enabled=true. Títulos de productos en esloveno.
- (14/12) Popup arreglado: decía BEZGRANITSI (código BG), ahora BREZMEJA.
- (14/12) PDF pasados a esloveno (copiados de la tienda de la app SI): Kamasutra x2, 100 seksualnih iger, 3-tedenski načrt, Načrt B, Način na daljavo, Od nič do tisoč (a este le cambié el aviso de copyright en español de las págs 9-10). Rutas viejas en %TEMP%\jdd_imp\backup_pdfs_juego_si_2026-12-14.json; PDFs bajados en %TEMP%\jdd_imp\si\pdfs.
- PENDIENTE PDF en búlgaro: juego 112 págs (no existe en SL), Tematski večeri, Detektivski par (la versión SL de la app tiene ~39 págs en español), Popoln zaključek y Seks ki znova zaneti (la versión SL de la app tiene la TAPA en español). Fix Premature Ejaculation en inglés (276 págs).
- TRAMPA: subir a Impultienda desde un servidor local (fetch a 127.0.0.1) se cuelga en Chrome; subir con base64 dentro del JS o copiar desde /storage/v1/object/authenticated/downloads/<path> en el navegador.
- El PDF "Način na daljavo" manda a sinlimites-latam-distancia (español) y el PDF principal de la tienda de la app SI a sinlimites-latam-app (español): cambiar los links a las apps propias (ver apps-sinlimites-bg-si.md).
- Cobros (Impulpay apagado) y píxel: los conecta el socio.
- (14/12) El usuario sube A MANO los PDF que faltan (juego, Tematski večeri, Detektivski, Popoln zaključek, Seks ki znova zaneti, Fix PE): no tocarlos. Las apps Sin Límites propias de BG y SI (con versión a distancia) ya están hechas (apps-sinlimites-bg-si.md). Falta el video de la app en búlgaro y en esloveno (hoy está en inglés en las dos landings).
