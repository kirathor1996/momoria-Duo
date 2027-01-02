# The Box Atelier (cajas rígidas, EE.UU. y Tier 1 inglés)

(2027-01-02) Agustín cambió la modelo: ya NO se hace la de papelariaemksa (carpeta caixa); se modela https://gb.lumora-dp.com/ps (The Gift Box Blueprint, US$19,99 tachado 97, 500 proyectos, 4 bonos, garantía 30 días). Decidido por él: publicar en Impultienda en la tienda de "Cartas Navideñas" (cartasnavidenas.impultienda.ar) y pautar en EE.UU. y los países que se pueda, en inglés.

## Estado
- Borrador armado, SIN publicar: entornos\general\lumora\armar.py -> pagina.html (para Impultienda, con {{price}}) y vista.html (vista previa). Marca propuesta "The Box Atelier™" (sin aprobar). Comparación en lumora\ref\comparacion_cel.png y comparacion_pc.png.
- El producto NO existe todavía. La página promete 500 proyectos (10 estilos x 50 medidas), plantillas Letter/A4 y 4 bonos: generarlos antes de vender.

## Competidor (Olivia Davies, page_id 1392681703925660, al 2027-01-02)
- 72 anuncios: 46 de cajas (destino https://gb.lumora-dp.com/, misma página que /ps) y 26 de moldes de bolsos. El de cajas más viejo es del 11/12 (22 días), sin creativos duplicados, mismo texto en 36; 27 lanzados desde el 29/12.
- Países: US, GB, CA, AU, IE, NZ. Examen del curso: todavía no llega a 50+ anuncios ni 45 días, y no hay arbitraje (ya está en inglés). Avisado a Agustín.

## Antes de publicar
- La tienda de cartas está EN VIVO con Papá Noel (y upsell Reyes, vence el 06/01): respaldar el HTML y confirmar que no haya campañas apuntando ahí.
- Cambiar subdominio, correo de soporte (hoy cartasmagicasoficial), píxel nuevo, medios de pago por país. No activar el sello de garantía de 7 días (la página promete 30).

## Versión 2 (2027-01-02, pedido "cambiá el parafraseo y mejorá puntos"; sin aprobar todavía)
- Textos nuevos + cajas dibujadas por código, muestra de un plano con medidas, comparación, 3 pasos, para quién, 4 bonos con tapa, barra de compra fija en celular. Versión anterior: lumora\armar_v1.py y pagina_v1.html.
- El producto ahora además tiene que traer: medidas en pulgadas Y milímetros, diagramas numerados, guía de inicio. OJO: parche.py ya se aplicó sobre armar.py, no volver a correrlo.
- (2027-01-02) Agustín aprobó la v2 ("perfecto") y pidió una foto arriba del precio: lumora\img\cajas.jpg (ElevenLabs gpt-image-2.5-sunburst, 237 créditos). Al publicar hay que subirla a Recursos de Impultienda y cambiar src="img/cajas.jpg" en pagina.html. Higgsfield estaba sin créditos.
