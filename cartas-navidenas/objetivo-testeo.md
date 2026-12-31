# Objetivo de testeo (actualizado 2026-11-18)

- El producto es SOLO DIGITAL (carta personalizada en PDF).
- La tienda va en Impultienda (impultienda.ar) y se cobra con el método de pago que trae Impul tienda. La idea es no tener que abrir una LLC en EE.UU. Mercado Pago queda para Argentina.
- Mercados: Argentina, EE.UU. y "todo lo que se pueda" de LATAM.
- Las contraseñas no se pasan por el chat: el usuario inicia sesión él mismo. No conviene la traducción automática de las páginas, y la VPN no traduce nada: solo sirve para ver la página como la ve alguien de otro país.

## Cerebro "Capitan America" (curso del usuario), 2026-11-18
- Impultienda: según la clase del Módulo 4, se conecta con Mercado Pago o con Stripe; el usuario aclaró (2026-11-18) que permite cobrar con WHOP para vender al exterior sin LLC. Plan: Argentina con Mercado Pago y el exterior con Whop. La IA de Impultienda arma la página, los textos y los bonos; la entrega es automática; tiene upsells, y el upsell post-compra no está disponible con Mercado Pago de Argentina.
- La estructura de página que enseña el curso: ganchos visuales, dolores, beneficios, garantía y bonus. Ya la apliqué a las dos páginas (2026-11-18).

## Imágenes (2026-11-18)
- El usuario pasó las imágenes de cartasencantadas.com (fotos de sus cartas y sus personajes: los pajes Anita, Federico, Sofía y Tomás) para ponerlas en la página. NO las usé, porque son productos y personajes de otra marca.
- Lo que propuse: generar imágenes propias con el mismo estilo general (carta sobre un escritorio de madera, velas, sello de lacre), pero con ilustraciones y personajes nuestros.
- 2026-11-18: hice imágenes propias con HTML renderizado en Edge (sin IA): la carta y el sobre sobre madera, el diploma, la portada de los cuentos y anuncios de 1080x1080 y 1080x1920, en ES y EN. Están en el proyecto, en imagenes/.
## Precios y PDF (2026-11-18)
- Papá Noel y Reyes Magos salen AR$ 19.990 cada una (Reyes = upsell en el checkout). En la página, el precio de los Reyes está escrito a mano porque {{price}} solo trae el del producto principal.
- Precio tachado AR$ 29.990 (lo eligió el usuario el 2026-11-18), escrito a mano en el HTML porque {{original_price}} mostraba "AR$ 0". Los carteles dicen "33% OFF".
- Sección "¿Qué recibís exactamente?" (#contenido): mosaicos con las páginas reales de los PDF (imagenes/contenido-*.jpg, armados con PIL desde Temp/capcartas/pdf/prev) y la lista de las cartas y los cuentos.
- PDF en entregables/: pack-papa-noel.pdf, pack-reyes-magos.pdf, regalos-diploma-cuentos.pdf. Todos en español (los de la tienda en inglés están en tienda-ingles.md).

## Cobro (2026-11-19)
- Opciones del panel (Configuración → Pagos): USD (Stripe/PayPal), Multidivisa (Stripe internacional + MP Argentina), dLocal Go, Whop.
- Whop en Impultienda = "Impul Pay" (/dashboard/cartasnavidenas/impulpay): verificación APROBADA y activado (cuenta de cobro: el mail de squishy). Cada venta entra en la moneda del comprador y se pasa a USD/EUR con «Convertir». NO cobra en pesos: la tienda tiene que estar en USD, Multidivisa o tener un «Mercado» en otra moneda.
- TRAMPA: al pasar a Multidivisa los precios cargados NO se convierten, quedan en USD (se resolvió con Markets, ver abajo).

## Tienda única Multidivisa (2026-11-19, ESTADO ACTUAL)
- El usuario cambió de idea: UNA sola tienda para Argentina y LATAM. Tienda en modo Multidivisa; Impul Pay prendido para el exterior y Mercado Pago para Argentina.
- Precios cargados en USD (decisión del usuario): principal US$ 19.90 (tachado 29.90), Reyes US$ 19.90, bono valor percibido US$ 19.90. (Argentina: ver nota de Markets abajo, vuelve a AR$ 19.990.)
- Página publicada: impultienda/tienda-unica.html (español neutro, sale de tienda-latam.html, precios con {{price}}/{{original_price}}, pagos: tarjeta, Mercado Pago en Argentina, Apple/Google Pay).
- Probar otro país: /checkout?country=MX (o CO, etc.). Probado: MX → Whop MX$ 372,64; CO → Whop CO$ 65.831,83 con Google Pay, tarjeta, Bancolombia, Bre-B (precio de AR: ver Markets abajo).
- Precios: Diseño de ebooks → "Precio, título y más" (modal div.fixed, no role=dialog); script claude-navegador/precio.js <idx> <precio> [original].
- El tachado "Precio total" del checkout suma el valor del bono (AR$ 77.602): lo calcula Impultienda.
- 2026-11-19: redes cargadas en el pie de tienda-unica.html y publicadas: Instagram https://www.instagram.com/cartasmagicas.oficial/ y Facebook https://www.facebook.com/share/1KFUGHJ7LB/ ; se quitó el ícono de TikTok (no tienen). Antes de pegar, comparar con claude-navegador/comparar.js (la diferencia de largo panel/archivo es solo CRLF).

- 2026-11-19: el usuario quiere Argentina a AR$ 19.990 y EE.UU. a US$ 19,90. Se activó **Markets** (panel → Markets) en cartasnavidenas: market "Argentina" en ARS con precios fijos por ebook (Precio, título y más → "Precios por mercado"): principal AR$ 19.990 (tachado 29.990), Reyes AR$ 19.990, bono AR$ 19.990. Script: claude-navegador/mercado-precio.js <idx> <precio> [original]. Verificado con probar-precio.js: AR → AR$ 19.990; MX/CO/US → US$ 19.90. Efecto: con Markets activo, los países sin market pagan en USD (antes veían su moneda local).
- 2026-11-19: el usuario pidió cada país de LATAM en su moneda. Creados 11 markets más en cartasnavidenas con conversión automática (sin precio fijo) desde la base US$ 19,90: MX, CO, CL, PE, UY, PY, BO, GT, CR, DO, HN (script claude-navegador/market-nuevo.js "<Nombre>" <MONEDA> <COD> "<País>"; prueba: probar-paises.js <tienda> <países...>). Verificado: AR$ 19.990 / MX$ 372,64 / CO$ 65.832 / CL$ 19.770 / S/ 68,05 / UY$ 808. Ecuador, El Salvador, Panamá, EE.UU. y España quedan en US$ 19,90. PENDIENTE: el usuario dijo "el equivalente a $19.990"; se le preguntó si la base para LATAM es US$ 19,90 o el equivalente a AR$ 19.990 (~US$ 12,90).
- 2026-11-19: Email de soporte de la tienda LATAM (Configuraciones → General) = cartasmagicasoficial@gmail.com (antes squishyclubbox). Es el que ven los compradores en los mails de descarga. El login de Impultienda e Impul Pay siguen con el mail de squishy.
- 2026-11-20: Impultienda NO muestra el motivo de un pago rechazado (carritos abandonados bloqueado en plan Starter; se ve en Inicio → Actividad reciente); el detalle estaría en el panel de Whop. El "Ninguno" de la página Impul Pay es el selector de impuestos, no el método de pago. Scripts: claude-navegador/pagos-chk3.js / pagos-chk4.js.
- 2026-11-20: Upsell post-compra en Impultienda = Marketing → Post-compra (/dashboard/<tienda>/marketing/post-compra), funnels "Por producto principal" (modo Automático ofrece con descuento los upsells que NO se compraron en el checkout) o "Disparar siempre" (usa upsells marcados "solo post-compra"). Plan Starter: 1 upsell por tienda (usado por Reyes en ES; el elfo de EN se eliminó el 2026-11-23). Post-compra SÍ cobra con Mercado Pago AR (comprobado en Maplish el 16/12, ver general/marca-maplish.md). Todavía no se creó ningún funnel.
- 2026-11-21: "Carrito abandonado" = inició el checkout y no pagó. "En proceso" en Actividad reciente = voucher en efectivo sin pagar, no un error. Si el Chrome 9333 está cerrado, se abre con chrome.exe --remote-debugging-port=9333 --user-data-dir=C:\Users\AGUSTIN\claude-navegador\perfil (sesiones guardadas). Script: claude-navegador/proc-chk.js.
- 2026-11-21: debajo de los 3 botones /checkout de la landing va <p class="seguro"> "🔒 Pago 100% seguro · Datos protegidos" (CSS .seguro en tienda-unica.html). Publicado en vivo. Backups en impultienda/backup/*.bak-seguro.html.
- 2026-11-21: upsell Reyes ahora con precio tachado: base US$ 29,90 y market Argentina AR$ 29.990. En el checkout se ve "-33%" ~~AR$ 29.990~~ +AR$ 19.990 (MX ~~568,98~~ 378,68; US ~~29,90~~ 19,90). Verificado con claude-navegador/chk-checkout.js.
