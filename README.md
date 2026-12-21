# Planificación de contenedores

Herramienta para planificar los despachos de contenedores de exportación de Forestal Río Claro, por cotización.

## Qué hace

- Lista de cotizaciones con N° de cotización, año y cliente.
- Hoja de despacho por cotización, con la misma estructura de la planilla de planificación:
  DESPACHADO (fecha y semana), CTNRS, CTN REAL, BANCOS X CTN, UDS PROGRAMADO y UDS DESPACHADAS.
- Productos con diámetro, largo, palos por ruma (UDS BANCO) y bancos por contenedor por defecto (BN/CNT).
- Cálculo: UDS PROGRAMADO = bancos por contenedor × palos por ruma × contenedores.
- Saldo y % despachado por producto.
- Cierre de cotización con un solo botón, y reapertura.
- Resúmenes: contenedores programados por mes, contenedores enviados por mes, y unidades por producto
  (solicitado, enviado y faltante).

## Estado

Prototipo con datos de ejemplo (LOS OLIVOS). Los cambios se guardan solo mientras la página está abierta.

## Próximos pasos

- Conectar con Google Sheets mediante Apps Script, como en `registro-maquinas`.
- Cargar las cotizaciones reales.

## Uso

Abrir `index.html` en el navegador. Usa Bootstrap desde su CDN, así que necesita conexión a internet.
