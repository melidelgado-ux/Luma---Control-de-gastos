# Mapa funcional y técnico

## Pantallas

`index.html` declara las vistas y formularios; `app.js` enlaza controles, mantiene el estado y renderiza el contenido.

- Inicio: disponible en USD/ARS, porcentaje libre, métricas y próximos pagos.
- Gastos: filtros, agrupación por categoría, vencimientos, recurrencia, pagos y detalle.
- Ingresos: registros en ARS o USD, detalle y tipos fijos/extra.
- Freelo: tareas con fecha y horas; el ingreso de freelo deriva del mes anterior.
- Cotizaciones: registro de tipo de cambio por fecha.
- Estadísticas: resúmenes gráficos.
- Avisos, perfil y catálogos: notificaciones, exportación, proyectos y categorías.

## Estado y persistencia

El estado principal reúne usuario, ingresos, gastos, cotizaciones, registros freelance, proyectos y categorías. `normalizeState()` completa y normaliza datos, incluyendo ingresos base y gastos recurrentes.

Al iniciar, `initFirebase()` escucha cambios de autenticación. Si hay usuario, carga el campo `state` del documento `users/{uid}`; si no existe, prepara el estado inicial. Los guardados se escriben con `setDoc` y un retraso de 250 ms, salvo guardado inicial inmediato. El documento también guarda `updatedAt` del servidor.

El botón de acceso con nombre/email usa autenticación anónima y actualiza el perfil visible; Google utiliza popup. Al cerrar sesión se reinicia el estado en memoria.

## Cálculos y formato

- Los montos se presentan en pesos argentinos y dólares estadounidenses.
- El tipo de cambio se consulta por fecha desde los registros guardados.
- Los ingresos fijos se materializan para el mes configurado en el código.
- Las horas freelance del mes anterior se multiplican por una tarifa base de USD 10/h, con override manual previsto en el registro de ingreso.
- Los gastos recurrentes generan una instancia para el mes configurado.

## Implementación

- `index.html`: pantallas, diálogos y formularios.
- `styles.css`: layout móvil/escritorio, componentes, estados y colores.
- `app.js`: modelo, cálculos, renderizado, eventos, Firebase y exportación CSV.
- `firebase-config.js`: configuración del cliente Firebase.
- `firestore.rules`: acceso por propietario autenticado.

## Consideraciones al retomar

`today`, `monthKey`, `monthLabel` y varios valores iniciales de fecha están fijados a junio de 2026 en el código. Confirmar la intención antes de cambiar el comportamiento mensual; no asumir que la fecha del dispositivo gobierna actualmente todos los cálculos.
