# Mes financiero configurado en código

- **Estado:** observado; intención por confirmar.
- **Evidencia:** `app.js` fija `today`, `monthKey` y `monthLabel` en junio de 2026; formularios y cálculos usan esos valores.
- **Consecuencia:** el periodo afecta ingresos fijos, gastos recurrentes, resúmenes y exportación.
- **Criterio:** confirmar el comportamiento esperado antes de reemplazarlo por fechas dinámicas o una selección de periodo.
