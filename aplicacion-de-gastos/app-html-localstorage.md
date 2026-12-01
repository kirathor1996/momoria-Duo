# App de gastos: estado inicial (2026-11-24)

- La app es un solo archivo `index.html` en la carpeta del proyecto (HTML+JS, sin servidor).
- Guarda los datos en localStorage del navegador, clave `gastos_agus_v1`. Cada gasto: {id, fecha (YYYY-MM-DD), desc, cat, monto, quien: "Agustina"|"Agustín"}.
- Tiene: carga/edición/borrado, resumen por mes con total por persona, lista agrupada por día, exportar CSV (separador ; para Excel en español), respaldo/restauración JSON.
- Esta versión local no comparte datos entre dispositivos; para eso está la versión compartida (abajo).

## Actualización 2026-11-24
- El usuario aclaró: es para gastos PERSONALES de la pareja (Agustina y Agustín), NO de la empresa. No mezclar con cuentas/herramientas de trabajo.
- Se hizo `version-compartida/` (Codigo.gs + Index.html + COMO-INSTALAR.txt): Google Apps Script como aplicación web, datos en la pestaña "Gastos" de una Google Sheet de la cuenta personal. Columnas: id, Fecha (texto ISO), Descripción, Categoría, Monto, Quién. Así los dos ven lo mismo desde el celular.
- (2026-11-24) INSTALADA: proyecto Apps Script "Gastos de la casa" en script.google.com (proyecto suelto, no dentro de una planilla; Codigo.gs crea sola la planilla "Gastos casa (datos)"). App web; la URL /exec la tiene el usuario. No le gusta nada que parezca Excel: quiere usarla como app del celular. Los cambios se publican con clasp (ver deploy-con-clasp.md).
- (2026-11-24) v2: pestaña "Gastos fijos" (pestaña Fijos en la planilla; Gastos tiene columna 7 "Fijo" = id del fijo pagado). "Pagar" precarga el formulario y crea el gasto con fijoId; un fijo está pagado en un mes si hay un gasto con ese fijoId en ese mes.
