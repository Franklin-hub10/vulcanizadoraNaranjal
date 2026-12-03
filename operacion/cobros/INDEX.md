# Índice de cobros confirmados

## Propósito

Indexar cobros confirmados de trabajos, proformas o ingresos adicionales, sin duplicar movimientos.

## Regla

- Una proforma confirmada no entra aquí automáticamente.
- Los ingresos adicionales sin trabajo vinculado deben mantener su registro de origen y se indexan solo después de la confirmación de cobro.
- Solo se registra un cobro cuando Joel indique que ya fue cobrado.
- Cada cobro debe relacionarse con su orden de trabajo cuando exista; si además existió una proforma previa, puede conservar también esa referencia.
- Formato de ID: `CB-YYYYMMDD-NNN`.

## Registros

| ID | Fecha de trabajos | Responsable | Registro | Total cobrado | Estado |
|---|---|---|---|---:|---|
| [CB-20261015-001](./CB-20261015-001.md) | 2026-10-15 | Joel | [2026-10-15-JOEL.md](../registros_diarios/2026-10-15-JOEL.md) | $163.75 | cobrado |
| [CB-20261016-001](./CB-20261016-001.md) | 2026-10-16 | Joel | [2026-10-16-JOEL.md](../registros_diarios/2026-10-16-JOEL.md) | $84.50 | cobrado |
| [CB-20261017-001](./CB-20261017-001.md) | 2026-10-17 | Joel | [2026-10-17-JOEL.md](../registros_diarios/2026-10-17-JOEL.md) | $79.00 | cobrado |
| [CB-20261018-001](./CB-20261018-001.md) | 2026-10-18 | Joel | [2026-10-18-JOEL.md](../registros_diarios/2026-10-18-JOEL.md) | $118.00 | cobrado |
| [CB-20261019-001](./CB-20261019-001.md) | 2026-10-19 | Joel | [2026-10-19-JOEL.md](../registros_diarios/2026-10-19-JOEL.md) | $37.00 | cobrado |
| [CB-20261020-001](./CB-20261020-001.md) | 2026-10-20 | Joel | [2026-10-20-JOEL.md](../registros_diarios/2026-10-20-JOEL.md) | $19.75 | cobrado (primer abono parcial de los trabajos del día) |
| [CB-20261020-002](./CB-20261020-002.md) | 2026-10-20 | Joel | [2026-10-20-JOEL.md](../registros_diarios/2026-10-20-JOEL.md) | $15.00 | cobrado (segundo abono parcial, confirmado 27/10) |
| [CB-20261021-001](./CB-20261021-001.md) | 2026-10-21 | Joel | [2026-10-21-JOEL.md](../registros_diarios/2026-10-21-JOEL.md) | $61.65 | cobrado |
| [CB-20261022-001](./CB-20261022-001.md) | 2026-10-22 | Joel | [2026-10-22-JOEL.md](../registros_diarios/2026-10-22-JOEL.md) | $29.00 | cobrado |
| [CB-20261022-002](./CB-20261022-002.md) | 2026-10-22 (informado) | Ingreso adicional | [2026-10-22-INGRESO-INFORMADO.md](../indicadores/2026-10-22-INGRESO-INFORMADO.md) | $400.00 | cobrado (confirmado 27/10; sin servicio vinculado) |
| [CB-20261023-001](./CB-20261023-001.md) | 2026-10-23 | Joel | [2026-10-23-JOEL.md](../registros_diarios/2026-10-23-JOEL.md) | $69.20 | cobrado |
| [CB-20261024-001](./CB-20261024-001.md) | 2026-10-24 | Joel | [2026-10-24-JOEL.md](../registros_diarios/2026-10-24-JOEL.md) | $84.50 | cobrado (cierre confirmado 27/10) |
| [CB-20261026-001](./CB-20261026-001.md) | 2026-10-26 | Joel | [2026-10-26-JOEL.md](../registros_diarios/2026-10-26-JOEL.md) | $119.25 | cobrado (cierre confirmado 28/10) |
| [CB-20261028-001](./CB-20261028-001.md) | 2026-10-28 | Joel | [2026-10-28-JOEL.md](../registros_diarios/2026-10-28-JOEL.md) | $98.45 | cobrado (cierre confirmado 28/10) |
| [CB-20261201-001](./CB-20261201-001.md) | 2026-12-01 | Joel | [2026-12-01-JOEL.md](../registros_diarios/2026-12-01-JOEL.md) | $18.00 | cobrado (confirmado 02/12) |

Los cierres históricos anteriores del índice de registros diarios no se migran automáticamente a este índice.

El ingreso adicional del 22 de octubre de **$400.00** está confirmado como cobrado desde el 27 de octubre y se registra una sola vez, independientemente de los servicios del taller.

El 20 de octubre constan dos cobros confirmados por **$19.75 y $15.00**, por un acumulado de **$34.75** sobre trabajos valorados en $44.75. El saldo de **$10.00** (parche 01) continúa pendiente y NO se cuenta como cobrado. Ver [PENDIENTES.md](./PENDIENTES.md).
