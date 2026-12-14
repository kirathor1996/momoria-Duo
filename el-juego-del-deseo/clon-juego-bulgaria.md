# Clon del juego (The Desire Game) a Bulgaria — 2026-12-14

- Se clonó la tienda Impultienda "The Desire Game" (c70e0a0a, formato EE. UU.: juego 112 págs + 4 bonos + upsells) a Bulgaria. Tienda nueva: bad5be18-903d-4cf2-854b-e512553ee148, EUR, juego 18,99 € (tachado 36,99 €). Lote b845f579.
- Costo: 1.244 tokens dejando afuera el upsell "Fix Premature Ejaculation" (c15cd4cf, el más caro ~295). Completo costaba ~1.819. Quedaron 311 tokens.
- Eslovenia: el usuario la hace A MANO (no hay tokens para clonarla).
- Por API (en la pestaña de 9446): duplicate-store {action:'localize_preview_batch', sourceStoreId, countries, skipEbooks} → esperar tokens.status 'ready' → {action:'localize_start_batch', sourceStoreId, countries, batchKey:'lote-<uuid>-<src8>-BG', rightsAccepted:true, tokensQuote, skipEbooks}. Progreso visible en /dashboard/markets/duplicar-tienda?store=<src>.
- Pendiente: cupón 10 % de la app y vincular la tienda de la app (sinlimites-bg) con la del juego.
