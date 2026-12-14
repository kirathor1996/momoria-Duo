# Sin Límites: Shopify AR vs Impultienda (2026-12-14)

- Datos 3-14/12: Shopify AR (/pages/sin-limites, tienda eljuegodeldeseook, ARS 26.990, cupón SINLIMITES 10 % hasta el 6/12): 1.007 sesiones, 208 llegan al checkout, 11 ventas = 1,09 %. Con cupón (3-6/12) ~1,5 %; sin cupón cae.
- Impultienda "Sin Límites" (tráfico casi todo MX, después UY y CO, 10 % de descuento hasta el 9/12): 2.238 visitas a la landing, 565 al checkout, 11 ventas + 2 upsells = 0,49 %. 30 de 43 pedidos quedaron "pending" (impulpay/PayPal): el checkout es el cuello.
- No es comparación pareja (distinto país). Recomendado: test A/B mismo país y mismo video.
- Cómo leer Shopify: Chrome 9446 tiene sesión de admin; GraphQL en /api/shopify/<handle> con header x-csrf-token (csrfToken del HTML del admin); shopifyqlQuery funciona (FROM sessions ... GROUP BY landing_page_path). Impultienda: tablas orders y visits (page=landing/checkout) en sb.impultienda.ar.
