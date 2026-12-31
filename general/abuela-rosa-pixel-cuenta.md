# Abuela Rosa: cuenta publicitaria y píxel

(2026-12-30) Agustín eligió la cuenta **Testeo USD 2** (act_2489136459113293, USD, hora BA), del portfolio "USD testeos 2" (business_id 1117033211296536). Sin método de pago todavía.

- Píxel nuevo **"Abuela Rosa" 2276524506576623**, creado ese día y conectado a esa cuenta. Cargado en Impultienda (Configuración > Meta / Tracking, a mano, con su token de API de Conversiones); reemplazó a 920973110537874 (Maplish/Sin Pausa), que en esta tienda ya no está.
- Verificado en vivo: PageView en / e InitiateCheckout 19.990 ARS en /checkout. Purchase SIN probar (sale con la compra de prueba).
- La conexión automática "API de conversiones con Meta" quedó apagada a propósito: Impultienda ya envía por servidor.
- La página de Facebook está en otro portfolio ("La cocina de la abuela Rosa"): revisar que se pueda elegir al armar el anuncio.
- Impultienda: prueba gratis del Plan Pro, quedaban 4 días el 30/12; después cobra solo.
- TRAMPA: en headless sin userAgent normal el píxel carga pero no manda eventos. Verificar con abuela-rosa\ref\pxv.js.
- TRAMPA: al generar el token en Meta queda visible en pantalla: no sacar captura en ese paso.
