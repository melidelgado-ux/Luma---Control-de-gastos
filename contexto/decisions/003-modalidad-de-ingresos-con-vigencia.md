# Modalidad de ingresos con vigencia

- **Estado:** decisión funcional solicitada por la usuaria e implementada.
- **Decisión:** la modalidad mensual/quincenal se guarda como cambios con mes de inicio. Un cambio elegido en Perfil rige desde el mes actual en adelante; los meses anteriores mantienen su modalidad.
- **Registros:** cada movimiento nuevo guarda fecha de pago y rango de período. Los descuentos se almacenan con monto negativo. Los movimientos anteriores se normalizan con el mismo día como inicio y fin de período.
- **Freelo:** la fecha de pago se elige al crear el movimiento en Ingresos; el monto usa las horas del mes anterior a esa fecha. No se asume un día fijo de cobro.
- **Compatibilidad:** los cambios viven en el estado existente de cada usuario en Firestore; no se cambia la ruta ni las reglas de acceso. Los movimientos históricos se conservan; solo se limpian tarjetas heredadas vacías de quincena desde el mes actual y se detiene su generación automática.
