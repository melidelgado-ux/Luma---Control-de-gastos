# Mapa funcional y técnico

## Pantallas

`index.html` declara las vistas y formularios; `app.js` enlaza controles, mantiene el estado y renderiza el contenido.

- Inicio: disponible en USD/ARS, porcentaje libre, métricas y próximos pagos.
- Selector de mes en el encabezado: permite navegar por periodos anteriores y no avanzar más allá del mes actual.
- Gastos: filtros, agrupación por categoría, vencimientos, recurrencia, pagos y detalle.
- Ingresos: registros en ARS o USD, detalle, fecha de pago y período cubierto; la modalidad mensual/quincenal tiene vigencia desde el mes en que cambia en Perfil.
- Freelo: tareas con fecha y horas; el ingreso de freelo deriva del mes anterior.
- Cotizaciones: registro de tipo de cambio por fecha.
- Estadísticas: resúmenes gráficos.
- Avisos, perfil y catálogos: notificaciones, exportación, proyectos y categorías.

## Estado y persistencia

El estado principal reúne usuario, ingresos, gastos, cotizaciones, registros freelance, proyectos y categorías. `normalizeState()` completa y normaliza datos, incluyendo ingresos base y gastos recurrentes.

Al iniciar, `initFirebase()` escucha cambios de autenticación. Si hay usuario, carga el campo `state` del documento `users/{uid}`; si no existe, prepara el estado inicial. Los guardados se escriben con `setDoc` y un retraso de 250 ms, salvo guardado inicial inmediato. El documento también guarda `updatedAt` del servidor.

Google es el único método para acceder a un tablero persistente. Las sesiones anónimas heredadas requieren vincular Google para conservar sus datos. La demo carga datos de muestra en memoria, bloquea los guardados a Firestore y descarta los cambios al salir.

## Cálculos y formato

- Los montos se presentan en pesos argentinos y dólares estadounidenses.
- El tipo de cambio se consulta por fecha desde los registros guardados.
- El periodo inicial se deriva de la fecha actual; los cálculos y registros visibles siguen el mes seleccionado.
- Las horas freelance se registran en su mes trabajado. Al crear un movimiento Freelo desde Ingresos se elige fecha de cobro; el monto toma las horas del mes anterior a esa fecha y el período muestra ese mes trabajado. La tarifa base es USD 10/h y el ingreso admite override manual.
- Los gastos recurrentes generan una instancia para el mes seleccionado.

## Implementación

- `index.html`: pantallas, diálogos y formularios.
- `styles.css`: layout móvil/escritorio, componentes, estados y colores.
- `app.js`: modelo, cálculos, renderizado, eventos, Firebase y exportación CSV.
- `firebase-config.js`: configuración del cliente Firebase.
- `firestore.rules`: acceso por propietario autenticado.

## Consideraciones al retomar

El periodo inicial depende de la fecha del dispositivo; `selectedMonthKey` conserva la selección visible. Antes de cambiar esta lógica, revisar cómo afecta ingresos fijos, gastos recurrentes, formularios y exportación.
