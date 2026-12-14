# Tienda del juego en Eslovenia (Impultienda) — 2026-12-14

- Tienda nueva cc8747fe-bb4f-49b2-812a-be66193e4044, https://thedesiregame-si.impultienda.ar, nombre "Igra poželenja". Se hizo con la copia COMÚN de Impultienda (duplicate-store action:'copy' {sourceStoreId, name, slug, currency}), que NO gasta tokens ni traduce. Fuente: la tienda de Bulgaria (bad5be18), que ya tenía todas las correcciones.
- Landing traducida a mano al esloveno (pareja en dual: "prenesita", "vajin"). Archivos y scripts en %TEMP%\jdd_imp\si (tr_sl.py = textos y reseñas, landing_sl_final.html). Respaldo: %TEMP%\jdd_imp\backup_landing_juego_si_antes_traduccion_2026-12-14.json.
- Imágenes rehechas desde los originales en inglés de TDG (imgfix.py + mk_principal/mk_b1/mk_b2/mk_b3.py; banners con scripts\banner_si.py; mockup Tematski večeri en si\tn). Kamasutra, 100 iger, Od nič do tisoč y el mockup de la app salen de la tienda de la app SI (f712bf02).
- Botón de la app y popup: código BREZMEJA, link a eljuegodeldeseo-sinlimites-si. Video y póster de la app: en inglés (igual que BG).
- Mercado EUR "SI" (país SI): juego 18,99 € tachado 36,99 €, upsells con los mismos precios que BG. language='sl', markets_enabled=true. Títulos de productos en esloveno.
- PENDIENTE: los PDF de los productos siguen siendo los BÚLGAROS copiados de BG. Los eslovenos existen en la tienda de la app SI (bonos y upsells), salvo el juego de 112 págs y Tematski večeri. "Fix Premature Ejaculation" está en inglés. Cobros (Impulpay apagado) y píxel: los conecta el socio.
