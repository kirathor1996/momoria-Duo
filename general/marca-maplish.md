# MAPLISH (300 mapas de inglés): producto, tienda, redes y campaña

El usuario definió la marca **MAPLISH** (el provisorio "INGLÉS ORDENADO" ya no va). Aplicada en marca de agua de los videos, pack, tapas, pie de cada mapa y nombres de los PDF. Detalle técnico en Desktop/video para mapas de ingles/VIDEOS_NUESTROS/LEEME.md.

## Producto (2026-11-24)
- Escritorio\video para mapas de ingles\PRODUCTO_300_mapas (LEEME.md explica todo): 6 PDF (A1-C2, 300 mapas), 300 MP3 (edge-tts voces Jenny/Guy), contenido en JSON editable y scripts para regenerar (variable MARCA). Español neutro sin vos/tú.
- Pendiente: hosting de audios + QR por mapa, 4 bonus, revisión humana del contenido, testimonios.

## Videos y voz
- Los 4 videos del test (C1-1, C1-2, C2-2, C3-1) están en VIDEOS_NUESTROS/FINALES, con voz real de Agustina y marca MAPLISH. Script crear_videos.py (páginas de mapas animadas con PIL/ffmpeg + subtítulos karaoke ASS).
- Preferencias (2026-11-25): de a UN video por vez para aprobar; una sola voz en todo el video (también la frase en inglés); nada robótico, clara y sin eco. No le gustó la voz clonada con Chatterbox TTS.
- Herramienta de voz: Duo\herramientas\clonar-voz (.venv Python 3.11, torch 2.6.0+cu124, RTX 3060 Ti; setuptools<81 para perth). Chatterbox es MIT (XTTS y F5 son no comerciales). sacar_eco.py quita eco (audio-separator). TRAMPA: instalar paquetes con uv puede reemplazar torch por uno sin GPU; usar --no-deps y no instalar diffq.
- TRAMPA TTS: "del A1" suena "de la 1"; "sin cuotas" suena "cinco cuotas"; con texto largo el clon inventa palabras al final; escribir "a uno"/"ce dos". Verificar con faster-whisper.

## Página de Facebook e Instagram
- (2026-11-25) Página creada desde el Facebook de Agustina: https://www.facebook.com/profile.php?id=61596679392923 (Educación, Empresa, maplish.oficial@gmail.com), con logo, portada y presentación (FACEBOOK_MAPLISH, crear_fb.py). Página para anuncios: ID 1392227443981721 (no figura en promote_pages pero Agustina tiene ADVERTISE).
- WhatsApp no conectado e invitaciones no enviadas (a decidir por el usuario).
- Instagram @maplishoficial (IG 17841476193328034, vinculado a la página): 6 carruseles publicados (Escritorio/video para mapas de ingles/INSTAGRAM_MAPLISH). TRAMPA: el token de Ads Manager no publica en IG (#10); se publica por la web con herramientas/cdp/igpost.js (IGN=n), recorte 4:5 obligatorio. Fijar publicaciones solo en la app.
- Pendiente: Meta bloquea sumar la página al portfolio y ver activos del píxel hasta que Agustina verifique identidad (login Microsoft con su hotmail) en el Chrome 9445.

## Navegador
- Chrome visible puerto 9445, perfil herramientas/chrome-maplish (sesión de Agustina). Helper: herramientas/cdp/cdp.mjs. Subir archivos: Page.setInterceptFileChooserDialog + click + DOM.setFileInputFiles con rutas con "/" (con "\" falla).

## Drive de entrega (2026-11-25)
- Drive de maplish.oficial@gmail.com (con "i"): carpeta "MAPLISH - 300 mapas de inglés (A1 a C2)" https://drive.google.com/drive/folders/1EW3obpSOkGHqfyqKA-_q1F5KNJ4-_dum (pública, lector), "1 - Mapas en PDF" (6 PDF) y "2 - Audios" (16 zip). Es el link para Impultienda.
- La copia del Drive personal (folders/1T_oohijEv6rjwP0j4heR_Y1p48bhjfSJ) no usarla.
- TRAMPA CDP: hay 2 pestañas de Drive en el 9445 y cdp.mjs elige la primera que matchea: usar URL exacta.

## Tienda y landing en Impultienda (estado al 2026-11-26)
- maplish.impultienda.ar (dashboard impultienda.ar/dashboard/maplish); thestoicpath.impultienda.ar ya no abre. Es una de las 2 tiendas del plan Starter (la otra es Cartas Navideñas). Idioma es-AR, soporte maplish.oficial@gmail.com.
- Modo de cobro "Pesos argentinos" (test solo en AR): AR$ 19.990, tachado AR$ 59.990, cargado en el ebook; cobra Mercado Pago (cuenta de Agustina Luna Suarez, seller 252085739). Markets/Multidivisa desactivados. Si se sale a otros países: volver a Multidivisa y recargar precios en USD. Link externo = Drive de maplish.oficial. Sin upsells.
- Píxel: SOLO el de Agustina 920973110537874 ("Lacocinadealba", portfolio "La cocina de alba" 4377696989216783) con token CAPI.
- La landing final la armó el usuario con el formato de la competencia: no reemplazarla.
- Íconos IG/FB/mail en el pie. Contador de 10 min fijo arriba, SIEMPRE visible (al llegar a 0 vuelve a 10:00), franja VERDE #16a34a como el botón (sin mezcla de colores). Impultienda no quita los <script>.
- Garantía de 7 días: SELLO DORADO (Recursos maplish-sello-garantia-7.webp) + "Comprá con tranquilidad / si tenés cualquier problema... te ayudamos". SIN texto de devolución del dinero ni FAQ de reembolso.
- Pendiente: sección de reseñas con capturas reales de clientes (las manda el usuario).
- Archivos en LANDING_MAPLISH (con respaldos .bak); última versión registrada: landing_barra_verde.html.

## TRAMPAS CDP en Impultienda
- Pestaña inactiva cuelga Runtime/screenshot: curl /json/activate/<id> antes. "Eliminar" usa confirm(): sobreescribir window.confirm=()=>true. "Contexto para la IA" tiene botón propio.
- Editor de Contenido: usar herramientas/cdp/imp20.js (clic en textarea, setter nativo sin el último carácter + evento input, último carácter con Input.insertText, click en "Guardar cambios"). Ctrl+A por CDP dejó de andar. Verificar que el body enviado tenga lo nuevo.

## Campaña de test en Meta (2026-11-26)
- Cuenta de Agustina act_1596834421363646 "La Cocina De Alba" (USD, zona AR); es la única de sus cuentas con el IG.
- Original: 120250348029710491 "MAPLISH | ABO testeo 4 ganchos | AR", 4 conjuntos ABO USD 5/día (regla: 1 video por conjunto), compra, AR, Advantage+ 18-65, inicio 27/11 00:00, creada en pausa; nunca gastó (corrió una copia, ver abajo). Las anteriores se eliminaron. Script: herramientas/cdp/rehacer.js.
- API desde la pestaña de Ads Manager con el token EAA del HTML, contra adsmanager-graph.facebook.com con credentials:'include'. Videos: FormData a /advideos. DELETE no borra: POST status=DELETED. start_time pasado no se edita: poner la fecha al crear.
- OJO: hay 3 borradores viejos ("Revisar y publicar (3)"): no tocar ese botón sin revisar.
- (2026-12-01) RESULTADO TEST: el usuario dice que "no funcionó". La que corrió fue una COPIA creada por el usuario el 29/11 (120250381672380491, 3 conjuntos a USD 8 y 1 a USD 5); la original 120250348029710491 nunca gastó. Al 01/12: USD 18,24, 3.604 impresiones, CTR 0,9-1,3 %, CPC USD 0,33-0,58, 29 visitas a la landing, 0 InitiateCheckout, 0 compras. Mejor gancho por clic barato: C3-1 Escucha. Lectura: el anuncio atrae clics, pero la landing/oferta no lleva a nadie al checkout. Al 01/12 la copia SEGUÍA ACTIVA (se le preguntó al usuario si pausarla).
- (2026-12-01) Biblioteca AR: el clon "Ingles en Mapas" (ingles-en-mapas.impultienda.ar) SIGUE activo desde el 15/11 (~16+ anuncios; AR$ 19.999 + 4 bonos + garantía 30 días). Nuevos: "We English Ebooks" (easy-grow.impultienda.ar, 95 mapas A1-B1 a AR$ 12.999, ataca a los clones "lo venden 5 páginas"), "Aprendamos Inglés" (aprendamosingles.online, 24 anuncios), mapaingles.impultienda.ar. idiomapa: 0 activos. Nuestra landing NO tiene bonos, ni reseñas, ni un audio de muestra. Recomendación dada: mejorar oferta primero (bonos + precio) y sumar audio de muestra y prueba social.
- (2026-12-01) OFERTA V2: precio AR$ 14.990 (tachado 59.990) + 3 BONOS en Escritorio\video para mapas de ingles\BONOS_MAPLISH (generar_bonos.py, contenido en contenido/viajes.py y verbos.py; PDF + audios edge-tts verificados con Whisper): 1) 200 frases para viajar con audio (V01-V10), 2) 100 verbos irregulares en 5 familias con audio (I01-I10), 3) plan de 30 días con calendario por nivel. Para entregar: SUBIR_DRIVE/"3 - Bonos de regalo" (3 PDF + 2 zip) va dentro de la carpeta de Drive de entrega; SUBIDA el 2026-12-01 (folders/1Zw_sA-mVONsLFxUFZTelpdKvG2udnyq2, visible sin sesión). "Agregar bono" de Impultienda genera ebooks con IA: no sirve para archivos propios.
- (2026-12-01) Landing v2 (LANDING_MAPLISH\landing_v2_bonos.html; respaldo landing_antes_bonos.bak.html): video de muestra con audio del mapa 141 (Recursos no acepta mp3, sí mp4: imagen fija + audio), sección de 3 bonos con valor tachado (9.990 / 7.990 / 4.990, total 22.970), tabla "No es otro PDF de mapas", bonos en la tarjeta de oferta (valor total 82.960), check "3 bonos de regalo" en el hero y FAQ de bonos. Sin reseñas inventadas.
- (2026-12-01) Chrome 9445 ya tiene sesión de Google en maplish.oficial. TRAMPA CDP en Drive: el menú "Nuevo" anima lento con la ventana en segundo plano; abrirlo, esperar y recién ahí clic en "Subir archivo" (95,136) con Page.setInterceptFileChooserDialog + DOM.setFileInputFiles. Los menuitem tienen offsetParent null (usar getBoundingClientRect).
- (2026-12-01) Ads Manager (cuenta act_1596834421363646, figura como "La Cocina De Alba"): creado el valor predefinido de columnas "Embudo de venta (testeo)" = Entrega, Monto gastado, Presupuesto, CPM, Impresiones, Frecuencia, CTR enlace, CPC enlace, Clics enlace, Visitas landing, Costo/visita, Pagos iniciados, Costo/pago iniciado, Compras, Costo/compra, Valor conv., ROAS, % reproducciones 3 s por impresiones (hook rate). TRAMPA CDP: en "Personalizar columnas" el buscador abre un popover encima de la lista; verificar con elementFromPoint antes de clicar un checkbox.
- (2026-12-03) VENTAS: con la oferta v2 (14.990 + 3 bonos) el usuario reporta 3 ventas el 02/12 y 3 en la mañana del 03/12. Siguiente paso acordado en charla: sumar upsell en carrito y post compra para subir el ticket. Ideas dadas: cuaderno de 300 ejercicios con respuestas (AR$ 4.990, recomendado), flashcards con audio (3.990), 40 mapas de inglés para el trabajo (5.990); post compra: plan 90 días + 60 mapas de conversación (7.990) con downsell 4.990. Según la nota del curso (cerebro Capitan America, 09-upsell-aov) Impultienda SÍ permite post compra con Mercado Pago AR (Shopify no). Falta verificar en el panel si el upsell acepta archivo/link propio.

## Upsells y post compra (2026-12-03)
- Carpeta Escritorio\video para mapas de ingles\EXTRAS_MAPLISH: contenido/*.json (trabajo, conversacion_1/2, flashcards_1/2), generar_extras.py (PDF + audios edge-tts; reusa diseño de generar_pdf.py), cuaderno_lib.py (ejercicios derivados de los 300 mapas), armar_subir_drive.py (arma SUBIR_DRIVE), check_desborde.py.
- Productos y precio sugerido: Upsell 1 Cuaderno 1.200 ejercicios (AR$ 4.990) · Upsell 2 500 flashcards con audio (3.990) · Upsell 3 Inglés para el trabajo 40 mapas T01-T40 con audio (5.990) · Post compra Pack 60 conversaciones C01-C60 con audio + Plan 90 días (7.990) · Downsell solo 60 conversaciones (4.990).
- Drive maplish.oficial, carpetas SEPARADAS de la del producto principal (si no, todos los compradores las reciben gratis): Upsell 1 folders/1WUPvo-75Vfrr8ueZyrY3NLIK0wE8mw5q · Upsell 2 folders/1VnO_hrtDPf4a9Zsnn1coAtz5FR6J0qN4 · Upsell 3 folders/1YhZ0zxmADUlW8fYedbmSebixj5QAME2a · Post compra folders/1Z6fYsbxlvWYk1EUZrU7UoQkF5RjCbBN7 · Downsell folders/1fUoTlKPiWE25iuHYH1KbHvg4MLFmgFuh.
- TRUCO subir carpetas enteras a Drive por CDP: herramientas/cdp/xdrop.js (Input.dispatchDragEvent con files = rutas de carpetas, separador "\"). "Subir carpeta" con setFileInputFiles NO funciona (mode selectSingle).
- TRAMPA: al compartir varias carpetas seguidas Drive responde "No puedes compartir información en este momento"; esperar y reintentar de a una. Verificar sin sesión con curl a drive.google.com/drive/folders/<id> (200 = público, 302 = restringido). Las capturas del Chrome 9445 salen viejas si la ventana está atrás: /json/activate antes.
- (2026-12-03) Impultienda plan Starter (prueba gratis, 31 días restantes al 03/12; US$20/mes, 4% comisión): 2 bonos y 1 upsell. CARGADO el Upsell 1 Cuaderno (AR$ 4.990, tachado 12.990) en Diseño de ebooks → Agregar upsell → ⋮ "Pegar link" (folder 1WUPvo...), "solo post-compra" APAGADO → aparece en el checkout como "Sumá a tu compra" (verificado en maplish.impultienda.ar/checkout). El funnel post-compra (Marketing → post-compra) NO está armado. TRAMPA: subir imagen del upsell falla (POST a sb.impultienda.ar/storage ... net::ERR_FAILED, con PNG y JPG de 80 KB); portada lista en EXTRAS_MAPLISH\portadas\cuaderno_portada.jpg. Los upsells 2, 3, post compra y downsell necesitan plan Max. (2026-12-03 tarde) Verificado: las 5 carpetas del Drive tienen todos sus archivos (igual que SUBIR_DRIVE) y las 5 son públicas como Lector (curl 200).
