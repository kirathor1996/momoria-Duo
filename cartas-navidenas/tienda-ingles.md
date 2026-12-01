# Tienda en inglés "Letters from Santa" (cerrada; quedan los materiales)

- ESTADO: la tienda se pisó con The Stoic Path el 2026-11-23 y desde el 26-11 vende MAPLISH (ver general/marca-maplish.md). lettersfromsanta.impultienda.ar da 404 y el upsell del elfo se eliminó.
- Países recomendados: EE.UU., Canadá, Reino Unido, Australia (después Irlanda y Nueva Zelanda). Precio usado: US$ 19.90 (tachado 29.90), tienda en USD + Impul Pay.
- PDFs en entregables/: santa-letters-en.pdf, gifts-diploma-stories-en.pdf, elf-letters-en.pdf (7 cartas con "I'm Back!", 17 págs, nombre del elfo en blanco). Tamaño Letter (también A4 con "Fit to page"). Fuente: entregables/fuente/textos_en.json + armar_ingles.py → render con claude-navegador/pdf-letter.js (TRAMPA: pdf.js sale en A4). "Dear ____" sirve para niña y niño. No usar la marca "Elf on the Shelf".
- Sobre de santa-letters-en.pdf (pág. 15): silueta propia de Papá Noel en trineo (creativos EEUU/fuente/trineo.py → entregables/fuente/trineo.png).
- Página: impultienda/tienda-ingles-subir.html, generada por impultienda/fuente-en/armar_pagina_en.py (CSS/JS de tienda-unica.html + cuerpo-en.html; corta el CSS en el primer </style>). Legales como ventanas CSS :target en fuente-en/legal-en.html.
- Reseñas: las 5 reales de la tienda en español, con "translated from Spanish". Fotos en inglés: entregables/fuente/prev-en/.
- Redes: IG https://www.instagram.com/magicalletters.of/ · FB https://www.facebook.com/Magicalleters.
- Los creativos en inglés con imágenes los hizo el usuario: no rehacerlos.
- Análisis (2026-11-20): en Etsy hay kits de elfo a US$ 2-9 y muchos gratis → el elfo sirve como upsell, no como producto principal a US$ 19.90.
- Trampas Impultienda: en Configuración → General, "Contexto para la IA" y "Descripción al compartir" tienen botones propios. Con 2 tiendas, los scripts que buscan pestaña por URL ("/ebooks", "/recursos") pueden agarrar la otra: verificar con `node nav.js tabs`. Higgsfield gratis no genera imágenes.
