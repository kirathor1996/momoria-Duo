# Sin Pausa: creativos, campaña de Meta, Facebook e Instagram (2026-12-30)

## Campaña (cuenta act_1596834421363646, de Agustina)
- "SIN PAUSA | ABO 1-6-1 testeo | LATAM | 29-12" 120250812217630491 está ACTIVA (30/12: USD 37,33 gastados, 1 compra, leído por API). ABO, un conjunto por creativo, USD 30/día = 6 x USD 5, 15 países sin Honduras, 18-65 Advantage+, compra con píxel 920973110537874, IG @sinpausaparejas, link sinpausa.impultienda.ar, sin multianunciante. Creativos (creative_id): IMG 02 3000712886967290, IMG 04 2171036700442688, IMG 05 2388763955352896, IMG 09 1182849817448963, VID 1 2708801759546041, VID 2 2234975570439574.
- Scripts herramientas/cdp: sinpausa_nueva.js (crea, reanudable), sinpausa_ver_nueva.js (solo lee), sinpausa_nueva_estado.json, sinpausa_auditar.js. TRAMPA: crear creativos en paralelo da error 1487390; de a uno entra.

- EMBUDO al 31/12 11:10 (3er día): USD 68,10, 5.794 impresiones, CTR 2,42 %, 140 clics, 123 visitas, 18 pagos iniciados, 2 compras (USD 25,15), CPA 34, ROAS 0,37. Argentina: USD 45,37, 14 pagos iniciados, 1 compra. En la tienda: 2 cobradas (CO por PSE, AR por Mercado Pago) y 1 Nequi pendiente del mismo comprador de CO. El checkout anda. OJO: InitiateCheckout se dispara al ABRIR el checkout, sin cargar datos; el 31/12 hubo 5 en una hora con 2 visitas.
- Scripts de lectura: herramientas/cdp sp_embudo.js, sp_hoy.js; claude-navegador/maplish sp_ventas_ver.js, sp_estad_ver.js, sp_cel.js. TRAMPA: si una pestaña de Ads Manager da 'Error loading application', usar el id de otra pestaña abierta.

- PLAN ACORDADO con Agustín (31/12): dejar correr la campaña un día más sin tocarla y mirar el cierre el 01/01/2027 contra el EMBUDO de arriba. Si sigue mal, en este orden: 1) apagar solo los anuncios flojos; 2) mejorar la oferta en la misma página (precio más bajo en Argentina u oferta más fuerte); 3) cargar 5-10 anuncios nuevos, casi todos videos; 4) si tampoco vende, apagar Sin Pausa y pasar a otro producto. Pedir OK antes de cada cambio en campaña o precios. No rehacer la página: visita a checkout 14,6 % (curso 10 %).

## Creativos hechos (28/12, ElevenLabs, sesión de Agustín, Chrome 9445)
- 10 estáticos (4:5 y 9:16) + 2 videos 9:16 (30 y 27 s), español neutro LATAM, sin precio. Carpeta: Desktop\Sin Pausa - creativos\Listos LATAM neutro (28-12).
- Pedido de Agustín: foco en "app para reconectar con la pareja", no en juego picante.
- Cómo se hicieron: entornos\general\elevenlabs (ui.mjs, gen.mjs foto, ref.mjs, vgen.mjs clip, tts.mjs + ttsgo.mjs voz, est\ads.html + r.mjs, mont\comp.py con SOLO=1 para rehacer solo subtítulos). Fotos: Nano Banana 3 2K (~330 créditos). Clips: Gemini Omni Flash 1.2 1080p 4 s (~2.700). Voces v4: Amelia (V1) y Mauro (V2).
- Capturas reales de la app: Desktop\Sin Pausa - creativos\_fuentes (app\d1_*.png, d37_*.png; recortar el cartel de Netlify).
- Ángulos fuertes: el semáforo solo muestra lo que los dos marcaron en verde; Día 2 "cinco minutos abrazados, sin celulares ni tele"; Día 7 "La primera cita"; tracker de 100 días.
- TRAMPAS: el modelo de video bloquea parejas en la cama o abrazadas en el dormitorio (usar foto + zoom). En ffmpeg igualar rango de color antes de superponer PNG, o desaparecen los subtítulos. Openverse corta con 429 y stocksnap da 403.
- OJO: la app tiene textos en voseo: choca con anuncios en neutro para LATAM.

## Referencias
- Curso: para tráfico frío prioriza video (M03-024); con imágenes hace falta más volumen (M10-001); sirven para encontrar el ángulo y después guionarlo (M14-006).
- Barrido de la Biblioteca (328 anuncios): entornos\general\caza-parejas (barrido.mjs, top.py, hoja.py; puertos 9444, 9446, 9447 para correr 3 a la vez). Referencias: El Juego del Deseo (de Agustín), Kora/Tuki (AR, físico, 94-213 días), Deseo en pareja (AR, digital, 19.990, 48 días). Formatos: carta en la mano con palabra tachada, historia con cajita de pregunta, producto con flechas, digital en el celular, frase grande + producto.
- Límite: no usar testimonios ni "X parejas". La página dice que no es explícito: no copiar el tono de los juegos de cartas.

## Página de Facebook e Instagram (reutilizados de Maplish, decisión de Agustín)
- IG @maplishoficial (id 17841476193328034) ahora es @sinpausaparejas, "Sin Pausa". @maplish_ no se tocó. Página FB 1392227443981721, ya se llama "Sinpausaparejas" (presentación, logo y portada cambiados); correo de la página sigue maplish.oficial.
- Posts de inglés eliminados (originales en Desktop\video para mapas de ingles\INSTAGRAM_MAPLISH). Respaldo: Desktop\Sin Pausa - pagina de Facebook\respaldo Maplish. Los anuncios de Maplish (pausados) usan esa misma página. Herramienta: herramientas/cdp/dr.mjs.
- 6 imágenes publicadas en el IG (01, 02, 06, 05, 08, 07), texto neutro sin precio: herramientas/cdp/sp_igpost.js (IGN=nn, SECO=1 ensaya; textos en sp_ig_caps.json). TRAMPA: "Compartir en" ofrece el Facebook PERSONAL de Agustín (Agus Damico): dejar apagado.
