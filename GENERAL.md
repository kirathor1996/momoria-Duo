# General

Preferencias y datos que valen para todos los proyectos.

- (2026-11-19) TRAMPA: el puerto 9333 de Chrome es el navegador de trabajo del usuario (perfil claude-navegador, con Ads Manager abierto). Para pruebas headless usar otro puerto (ej. 9444) y verificar con Get-NetTCPConnection que esté libre antes de conectarse.
- (2026-11-26) Navegadores con puerto de depuración vistos en la PC: 9445 = Chrome perfil "chrome-maplish" (Duo\herramientas\chrome-maplish, proyecto Maplish: Ads Manager, Telegram, Impultienda), 9222 = "AlbaNavegador" (otro proyecto). El Chrome normal del usuario (donde tiene Shopify de El Juego del Deseo) NO tiene puerto de depuración. No usar el navegador de otro proyecto para tareas de este sin avisar.

- (2026-12-30) Videos para mostrarle a Agustín en el chat de Duo: mandar copia liviana (540x960 H.264, ~2 MB por 34 s: ffmpeg -vf scale=540:960 -crf 27 -movflags +faststart). Los de 1080p (~15 MB) no los veía; las copias sí. Para publicar se usa el original.
