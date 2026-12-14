# Luma — Dirección de diseño

## Producto

Luma organiza en un solo tablero los gastos y pagos, ingresos, cotizaciones del dólar y horas freelance. La interfaz está escrita en español rioplatense y presenta el producto como una herramienta personal para reducir la dependencia de una planilla.

## Principios observados

- **Lectura rápida:** el inicio prioriza saldo disponible, métricas y próximos pagos.
- **Acciones directas:** gastos, cotización y horas freelance están a un toque desde el tablero.
- **Contexto financiero visible:** montos en ARS y USD aparecen juntos cuando la conversión aporta contexto.
- **Seguimiento mensual:** el encabezado permite recorrer periodos anteriores y consultar el tablero del mes seleccionado.
- **Uso personal:** los datos se guardan asociados a la cuenta autenticada.
- **Salida portable:** el perfil permite exportar un respaldo CSV para continuar el trabajo en Google Sheets.

## Dirección visual observada

- Fondo azul noche con superficies translúcidas y efecto glass.
- Texto claro y secundarios en tonos lavanda/gris.
- Azul y cian como acentos principales; lima, verde, coral y ámbar distinguen estados y gráficos.
- La vista principal se presenta como una interfaz móvil dentro de un marco de teléfono, acompañada por una vista de escritorio.
- La hoja de estilos mantiene los valores de color como variables CSS al inicio de `styles.css`.

## Navegación y áreas

- Inicio y próximos pagos.
- Avisos.
- Gastos, filtros por estado y detalle.
- Ingresos y detalle.
- Registro de horas freelance y detalle.
- Estadísticas.
- Perfil y exportación.
- Catálogos de proyectos y categorías.

El detalle de cada pantalla y su comportamiento vive en [`contexto/design.md`](contexto/design.md); `index.html` y `app.js` son la referencia de implementación.

## Pendiente de definir

No se encontró un sistema formal de componentes, tipografía o tokens espaciales documentado. Si se modifica la dirección visual, primero confirmar esos criterios en el código y actualizar esta guía con evidencia.
