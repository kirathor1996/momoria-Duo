# Caza de ofertas de diabetes (2026-12-26)

Agustín pidió páginas y productos digitales de diabetes en todo el mundo (mínimo 20-30). Entregado en el chat: ~30 ofertas.
- Con 50+ anuncios: as365receitascheflu.lovable.app (BR, 875), happylibrarybooks.com (3 libros por 1, 510), Authentic Library (Nigeria, WhatsApp, 162), lacuisinedale.com (Thermomix FR, 93), uk.flavoursthatnourish.shop (75), primechoiice.shop (DE/IT/FR, 59).
- En español predominan recetarios por WhatsApp "pagá después", ninguno llega a 50 anuncios.
- Scripts reutilizables: entornos\general\caza-diabetes\scripts (barrido.mjs, agrupar.py, paginas.mjs, tipo.mjs); datos en caza-diabetes\datos. Sirven para cualquier nicho cambiando las consultas.
- TRAMPA: el Chrome headless del 9444 se cierra solo cada tanto; barrido.mjs lo vuelve a levantar. No correr dos scripts a la vez.
- La URL con view_all_page_id esta vez sí devolvió el total de anuncios sin sesión.
- (2026-12-30) Recomendación mía (sin decisión de Agustín todavía): recetario sin azúcar en formato 3 libros, lanzado en Italia (3 competidores digitales: Sophia Brown, Zero Zucchero, lacuisinedale). Alemania tiene 1 solo (Sophia Brown) = demanda sin validar según la skill cazar. Medido con 3 búsquedas por idioma.
- (2026-12-30) Agustín DECIDIÓ hacer este producto (recetario diabéticos) con la imagen de una señora como cara de las recetas. Propuesta: "Nonna Rosa" (personaje ficticio, sin títulos médicos), 3 libros, Italia, €19,90. Imagen pendiente: Higgsfield sin créditos (0,9, plan free).
- (2026-12-30) Recetario diabéticos: Agustín aprobó el nombre "Nonna Rosa" y quiere venderlo PRIMERO en LATAM y Argentina (no Italia). Se le avisó que el curso no corre salud en LATAM; falta su confirmación y ver competencia en español.
- (2026-12-30) Recetario "Abuela Rosa": Agustín confirmó LATAM + Argentina; la página copia la estructura de https://as365receitascheflu.lovable.app/ con fotos nuevas; quiere sumar 2 bonos (propuestos: menú de 30 días y guía para reemplazar el azúcar, sin confirmar). Ese día la página modelo mostraba 2 planes (R$10 básico / R$18 con 3 bonos).
- (2026-12-30) Agustín: montar el recetario en la tienda NONSTOP de Impultienda (la de EEUU sin uso). Borrador de página en entornos\general\abuela-rosa (armar.py -> pagina.html). NO publicado: falta OK para pisar NONSTOP (respaldar antes; ojo que en_respaldo.js puede pisar el respaldo de Maplish).
