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

La página lee y guarda en Google (hojas de cálculo + Apps Script). Pide una clave la primera vez y la guarda en el navegador. Sin la clave no se leen ni se guardan datos.

Las hojas son:

- Productos: maestra de productos activos, con las columnas CANTIDAD POR BANCO y BANCOS POR CONTENEDOR (pendientes de llenar).
- Cotizaciones 2026: líneas de pedido desde el listado de exportación.
- Planificación: estado de cada cotización (rondas, cierre), guardado por la página.

## Pendiente

- Llenar cantidad por banco y bancos por contenedor de cada producto.
- Cargar las rondas de despacho de cada cotización desde la planilla de Héctor.

## Uso

Abrir la página en el navegador e ingresar la clave. Usa Bootstrap desde su CDN, así que necesita conexión a internet.
