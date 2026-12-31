# Abuela Rosa: cuenta publicitaria y píxel

(2026-12-30) Agustín eligió la cuenta **Testeo USD 2** (act_2489136459113293, USD, hora BA), del portfolio "USD testeos 2" (business_id 1117033211296536). Sin método de pago todavía.

- Píxel nuevo **"Abuela Rosa" 2276524506576623**, creado ese día y conectado a esa cuenta. Cargado en Impultienda (Configuración > Meta / Tracking, a mano, con su token de API de Conversiones); reemplazó a 920973110537874 (Maplish/Sin Pausa), que en esta tienda ya no está.
- Verificado en vivo: PageView en / e InitiateCheckout 19.990 ARS en /checkout. Purchase SIN probar (sale con la compra de prueba).
- La conexión automática "API de conversiones con Meta" quedó apagada a propósito: Impultienda ya envía por servidor.
- La página de Facebook está en otro portfolio ("La cocina de la abuela Rosa"): revisar que se pueda elegir al armar el anuncio.
- Impultienda: prueba gratis del Plan Pro, quedaban 4 días el 30/12; después cobra solo.
- TRAMPA: en headless sin userAgent normal el píxel carga pero no manda eventos. Verificar con abuela-rosa\ref\pxv.js.
- TRAMPA: al generar el token en Meta queda visible en pantalla: no sacar captura en ese paso.

(2026-12-31) CAMPAÑA ARMADA EN PAUSA: "ABUELA ROSA | ABO 1-7-1 testeo | AR" 120252961366310561, 7 conjuntos de USD 5 (USD 35/día), solo AR, 18-65 Advantage+, compra con el píxel nuevo, inicio 5/1/2027 3:00 BA. Conjuntos y 7 creativos listos; ANUNCIOS SIN CREAR: Meta pide verificar un teléfono en la cuenta (error 3858013), lo hace Agustín. Después: correr herramientas\cdp\ar_campana.js (reanudable, estado en ar_campana_estado.json) con `node cdp.mjs 9445 ar_campana.js 'adsmanager\.facebook\.com/adsmanager/manage/ads'`, y ar_campana_ver.js para revisar (solo lee).
- Tarjeta YA cargada en la cuenta (reemplaza "sin método de pago"). La página de FB se puede usar en los creativos y ya tiene Instagram vinculado (17841457031024730).
- Piezas de anuncio: abuela-rosa\anuncios (version_anuncio.py): los videos llevan cierre "Toca el botón de abajo"; los de abuela-rosa\videos dicen "Link en mi perfil" y son para publicar en Instagram, no para pautar.
- TRAMPA: la pestaña manage/campaigns del 9445 da "Failed to fetch"; usar la de manage/ads.

(2026-12-31) DÓNDE SE VERIFICA EL TELÉFONO: Administrador de anuncios > Configuración de la cuenta publicitaria > Información de contacto (https://adsmanager.facebook.com/ads/manager/account_settings/information/?act=2489136459113293&business_id=1117033211296536). El celular cargado figura "Pendiente de confirmación" (el SMS no llega; líneas Claro).
- TRAMPA (31/12): el WhatsApp del mismo número quedó CONFIRMADO, pero enseguida después Meta seguía rechazando los anuncios (3858013): pide verificar el celular. El modo validate_only da "success" igual, así que no sirve para saber si se destrabó: hay que correr ar_campana.js.

(2026-12-31) CAMPAÑA VIGENTE: por la traba del teléfono, Agustín pidió pasarla a la cuenta de antes, "La Cocina De Alba" act_1596834421363646 (business 4377696989216783), con el píxel de antes 920973110537874. Campaña 120250839511920491, mismo armado (ABO 1-7-1, 7 x USD 5, AR, inicio 5/1/2027 3:00), 7 anuncios creados y en revisión. Figura ACTIVA: la prendieron desde el Administrador a las 00:26 (no fue el script). Estado en ar2_campana_estado.json; ar2_campana_ver.js solo lee; ar2_log.js muestra quién cambió qué.
- La tienda ahora tiene los DOS píxeles con token (2276524506576623 y 920973110537874); PageView e InitiateCheckout verificados en ambos. Se sumó con "Usar un pixel de mis otras tiendas" en Configuración > Meta / Tracking > Editar (copia ID y token solo). Ese píxel también recibe Sin Pausa: mirar ventas por campaña, no el total del píxel.
- La campaña de Testeo USD 2 (120252961366310561) queda EN PAUSA y sin anuncios, de reserva: no prender las dos.

(2026-12-31, 9:10) REVISIÓN PREVIA AL LANZAMIENTO: los 7 anuncios APROBADOS (activos), cuenta sana, gasto 0, inicio sigue 5/1/2027 3:00. La compra de prueba de Agustina (30/12 23:56, AR$19.990) figura ABANDONADA: no se pagó, así que Purchase y la entrega de los 3 PDF siguen SIN probar. Impultienda: 3 días de prueba del Plan Pro.
- Las 118 ventas del panel de lacocinadelanonarosa son de cuando la tienda era Maplish: no son de Abuela Rosa.
- Para revisar (solo leen): herramientas\cdp\ar_ventas.js (ventas y carritos, en pestaña nueva) y ar2_lanzar_chk.js (cuenta y eventos de los dos píxeles).

(2026-12-31) LANZADA: Agustín pidió no esperar al 5/1. Inicio de los 7 conjuntos pasado a 31/12/2026 09:11 BA (ar2_lanzar_ya.js), USD 35/día. Salió SIN compra de prueba pagada (se le avisó). Reemplaza todo "inicio 5/1/2027" de arriba.
