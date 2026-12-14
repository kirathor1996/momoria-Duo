# Apps Sin Límites en búlgaro y esloveno (2026-12-14)

- Hechas a partir de las apps en inglés publicadas (sinlimites-eeuu y sinlimites-us-distancia), traduciendo los 531 textos (interfaz + cartas). Marcas: SL "Igra poželenja · Brez meja" / "· Na daljavo"; BG "Играта на желанието · Без граници" / "· От разстояние".
- Carpetas y zips listos para Netlify Drop en "Ebook new juego del deseo\apps por pais\": eslovenia, eslovenia-distancia, bulgaria, bulgaria-distancia (+ app-sinlimites-<x>.zip). Nombres sugeridos: sinlimites-<x>.netlify.app (estaban libres el 14/12).
- Traducción y scripts en "apps por pais\_traduccion_bg_sl" (sl.tsv / bg.tsv = índice→texto sobre keys.json; tools\apply.py, build.sh, test.mjs). Si cambia la app en inglés, se re-corre build.sh.
- Probadas en Chrome a 390 px: sin errores de JS ni desbordes; cartas, ruleta, dados, fantasías y límites en el idioma.
- Netlify NO está logueado en el Chrome 9446: las sube el usuario (Netlify Drop). PENDIENTE después: cambiar los links de los PDF (app SI y BG, "Način na daljavo", "Режим от разстояние") que hoy mandan a sinlimites-latam-app / latam-distancia / us-distancia.
