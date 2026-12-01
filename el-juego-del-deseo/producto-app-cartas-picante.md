# App de cartas "Sin Límites": producto, web app y acceso

- (2026-11-19) Producto nuevo: una app de cartas como la que ya tienen, pero mucho más explícita y "sin límites", con prendas.
- Lo recomendado: web app (PWA) con link y QR, no App Store ni Google Play (rechazan contenido sexual explícito). Cobro por Shopify o el checkout que ya usan. En anuncios de Meta, la app se muestra censurada, con el formato de la carta tachada.

## Web app
- Carpeta "app el juego del deseo" (index.html, styles.css, app.js, cards.js con todo el contenido, sw.js y manifest), sin dependencias. Colores negro, bordó y dorado. Tiene +18, PIN, botón de pánico, termómetro de 5 niveles, prendas y castigos, doble o nada con comodines, temporizador, modo a ciegas, rol de quién manda, 7 mazos, ruleta y dados, fantasías en secreto, cartas propias y límites con palabra de seguridad. Todo en localStorage. TRAMPA: no usar la clase .back para el dorso de la carta (choca con el botón "volver").
- Adaptada a celular chico (320-412 px): la pantalla de juego entra sin scroll desde 360x640; en pantallas bajas los 4 botones van en una fila.
- (2026-11-20) Logo oficial (Escritorio\Logo JDD, logo_v2_borgona.png) vectorizado: app/logo.svg = versión oro; en CSS va como máscara (--logo) en .logo-amp, .amp-wm, .back-amp, .card-logo; icon.svg también. OJO: al cambiar proporciones con regex no tocar el aspect-ratio:5/7.2 de .card-wrap.
- Publicada en Netlify, una por país (ver apps-netlify-por-pais.md). OJO: esas versiones no piden código ni tienen botón de pánico.

## Acceso por código (2026-11-20)
- 5000 códigos DESEO-XXXX-XXXX en "codigos app juego del deseo (NO SUBIR)"; la app guarda solo huellas cyrb53 en codes.js; el link ?c=CODIGO activa solo. Generador: scripts/generar_codigos.mjs (conserva los viejos).
- El usuario vende en varias plataformas y eligió un único link general para todas (https://TU-DOMINIO/?c=<codigo general>). El código está en "codigos app juego del deseo (NO SUBIR)\LINK-GENERAL.txt" (no copiarlo acá). Es una huella más de codes.js (5001 en total); los códigos individuales siguen andando.
- Si se filtra: generar otro y borrar la huella vieja de codes.js (los celulares activados con el viejo quedan afuera).
