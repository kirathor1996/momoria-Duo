# Clon del juego (The Desire Game) a Bulgaria — 2026-12-14

- Se clonó la tienda Impultienda "The Desire Game" (c70e0a0a, formato EE. UU.: juego 112 págs + 4 bonos + upsells) a Bulgaria. Tienda nueva: bad5be18-903d-4cf2-854b-e512553ee148, EUR, juego 18,99 € (tachado 36,99 €). Lote b845f579.
- Costo: 1.244 tokens dejando afuera el upsell "Fix Premature Ejaculation" (c15cd4cf, el más caro ~295). Completo costaba ~1.819. Quedaron 311 tokens.
- Eslovenia: el usuario la hace A MANO (no hay tokens para clonarla).
- Por API (en la pestaña de 9446): duplicate-store {action:'localize_preview_batch', sourceStoreId, countries, skipEbooks} → esperar tokens.status 'ready' → {action:'localize_start_batch', sourceStoreId, countries, batchKey:'lote-<uuid>-<src8>-BG', rightsAccepted:true, tokensQuote, skipEbooks}. Progreso visible en /dashboard/markets/duplicar-tienda?store=<src>.
- HECHO 14/12: clon listo (thedesiregame-bg.impultienda.ar). App BG y SI: precio main del market EUR = 26,90 / 35,90 (tabla market_price_overrides, target_kind main) y cartel '50 %' -> '25 %' escrito a mano en la landing. Cupones store_coupons 10 %: BEZGRANITSI (app BG) y BREZMEJA (app SI).
- Landing del juego BG: franja 'НОВА КОЛЕКЦИЯ' + popup a los 2,5 s con código BEZGRANITSI, insertados debajo del banner (</picture> de jd-banner) en custom_code.full_html; botón al link de la app BG. Respaldos en %TEMP%\jdd_imp\backup_*.json.
- TRAMPA: desde AR la landing se ve en USD; para ver el precio de Bulgaria abrir con ?country=BG.
- Pendiente: el banner mobile del juego BG quedó en inglés (imagen sin traducir).
