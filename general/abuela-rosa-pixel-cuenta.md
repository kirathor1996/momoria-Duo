# Abuela Rosa: cuenta publicitaria y píxel

(2026-12-31) CAMPAÑA VIGENTE Y LANZADA: cuenta "La Cocina De Alba" act_1596834421363646 (business 4377696989216783), píxel 920973110537874. Campaña 120250839511920491, ABO 1-7-1, 7 conjuntos x USD 5 (USD 35/día), solo AR, 18-65 Advantage+, 7 anuncios aprobados. Agustín pidió no esperar al 5/1: inicio 31/12/2026 09:11 BA (ar2_lanzar_ya.js). Salió SIN compra de prueba pagada (se le avisó). Estado en ar2_campana_estado.json; ar2_campana_ver.js solo lee; ar2_log.js muestra quién cambió qué.

## Píxeles
- Píxel nuevo "Abuela Rosa" 2276524506576623. La tienda tiene los DOS píxeles con token (ese y 920973110537874); PageView e InitiateCheckout verificados en ambos. Se sumó con "Usar un pixel de mis otras tiendas" en Configuración > Meta / Tracking > Editar. El 920973110537874 también recibe Sin Pausa: mirar ventas por campaña, no el total del píxel.
- La conexión automática "API de conversiones con Meta" quedó apagada a propósito: Impultienda ya envía por servidor.

## Cuenta de reserva
- Testeo USD 2 (act_2489136459113293, business_id 1117033211296536, tarjeta cargada). Su campaña 120252961366310561 queda EN PAUSA y sin anuncios: no prender las dos.
- Trabada porque Meta pide verificar el celular (error 3858013): figura "Pendiente de confirmación" (el SMS no llega; líneas Claro). Se verifica en https://adsmanager.facebook.com/ads/manager/account_settings/information/?act=2489136459113293&business_id=1117033211296536. TRAMPA: confirmar el WhatsApp no alcanza, y validate_only da "success" igual; para saber si se destrabó correr herramientas\cdp\ar_campana.js.

## Pendiente y notas
- Pago y Purchase probados con la venta real del 1/1/2027 (ver abajo). La compra de prueba del 30/12 quedó ABANDONADA; los helados (order bump) siguen sin una compra.
- Impultienda: prueba gratis del Plan Pro, quedaban 3 días el 31/12; después cobra solo.
- La página de Facebook tiene Instagram vinculado (17841457031024730).
- Las 118 ventas del panel de lacocinadelanonarosa son de cuando la tienda era Maplish.
- Para revisar (solo leen): herramientas\cdp\ar_ventas.js y ar2_lanzar_chk.js.
- Piezas de anuncio: abuela-rosa\anuncios (version_anuncio.py), cierre "Toca el botón de abajo"; los de abuela-rosa\videos dicen "Link en mi perfil" y son para Instagram, no para pautar.
- TRAMPAS: en headless sin userAgent normal el píxel no manda eventos (verificar con abuela-rosa\ref\pxv.js). Al generar el token en Meta queda visible: no capturar la pantalla. La pestaña manage/campaigns del 9445 da "Failed to fetch"; usar manage/ads.
- (2026-12-31 16:20) DÍA 1: USD 23,51, 1.806 impresiones, 15 clics (CTR 0,83 %), 12 visitas, 22 pagos iniciados, 0 compras. OJO: los 22 son todos de VID 4 Torta de ricota (5 clics, 4 visitas) y de la franja de las 11: inflados por muy pocas personas. InitiateCheckout se dispara al ABRIR y en cada RECARGA del checkout (probado). Ningún carrito nuevo con datos en Impultienda. Leer hoy: herramientas\cdp\sb_nueva.mjs (pestaña propia, sirve si da "Failed to fetch"); eventos: claude-navegador\maplish\sb_ic.js.
- (2027-01-02 09:44) DÍA 3: acumulado USD 77,50, 10.205 impresiones, 136 clics (CTR 1,33 %), 108 visitas, 1 COMPRA. PRIMERA VENTA REAL: pedido #7924567, 01/01 21:17, AR$19.990 sin helados, Mercado Pago, atribuida por Meta a IMG A Oferta (o sea: pago y Purchase del píxel 920973110537874 funcionan). Por día: 31/12 USD 35,14 / 25 visitas / 23 IC (inflados); 1/1 USD 38,45 / 66 visitas / 2 IC / 1 compra; 2/1 hasta 9:44 USD 3,91 / 17 visitas / 0 IC. Cuello de botella: la página (2 IC en 83 visitas del 1 y 2/1 = 2,4 %; el curso pide 10 %). Leer acumulado y por día: herramientas\cdp\sb_total.mjs.
