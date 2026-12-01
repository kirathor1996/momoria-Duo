# App "Sin Límites" traducida a inglés y alemán (2026-11-26)

- Carpetas (en la carpeta del proyecto): "app the desire games (EN)" (EE. UU., The Desire Games · No Limits) y "app das spiel der lust (DE)" (Alemania, Das Spiel der Lust · Grenzenlos).
- Se generan desde la app en español con scripts\app_i18n\traducir_app.py: copia "app el juego del deseo", reemplaza textos de index.html/app.js/manifest/sw y pone cards_en.js / cards_de.js como cards.js. Si cambia la app en español, volver a correrlo (borra y rehace las dos carpetas; frena y avisa si no encuentra un texto).
- Mismo contenido que en español (83 cartas, 10 castigos, 30 fantasías) y mismo sistema de códigos (DESEO-XXXX-XXXX).
- Probadas en 360x640: sin desbordes. TRAMPA: en app.js hay textos entre comillas simples; un apóstrofo en inglés (can't) rompe el JS.
- OJO: antes de rearmar hay que frenar los http.server 8788/8789 (bloquean las carpetas).
- Publicadas en Netlify (ver apps-netlify-por-pais.md).
- Links con Tailscale Funnel (dependen de la PC prendida): EN https://desktop-bukarmv.tail1fb808.ts.net:8443 (puerto 8788), DE :10000 (8789). Apagar con "tailscale funnel --https=8443 off" y "--https=10000 off". La raíz :443 → 127.0.0.1:8765 es de OTRO programa: no tocarla.
- (2026-11-29) Clientes REALES de Alemania usan el link de Tailscale :10000 con ?c=. Se cayó (502) porque los http.server no corrían; se relevantan con python -m http.server 8789 --bind 127.0.0.1 (en carpeta DE) y 8788 (EN). Si un cliente dice que no anda, revisar eso primero.
- (2026-11-28) Zips en el Drive del usuario, "cualquiera con el link" (lector): EN https://drive.google.com/uc?export=download&id=1m8tdryOMJxqNFRLXq99dJsSEKc1BNzV5 · DE https://drive.google.com/uc?export=download&id=1TD_-dPWlheW_F3CKQV3becV8A2N-a5Do. OJO: en el celular un zip no se abre como app; al cliente le sirve el link publicado.
