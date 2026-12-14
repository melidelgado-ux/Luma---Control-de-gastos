# Modalidad de ingresos

Se añadió en Perfil la elección mensual/quincenal con historial de vigencia desde el mes actual, preservando la configuración de meses anteriores. En Ingresos, el botón + crea pagos, extras (incluidos seguro de salud y Freelo) o descuentos, con fecha de pago y período editable. Los descuentos se guardan como importes negativos y el respaldo CSV incluye las fechas de período.

Los movimientos existentes se conservan; cuando no tenían período, se muestra su fecha como inicio y fin. Se retiran solo las tarjetas heredadas vacías de quincena del mes actual en adelante y se detiene su generación automática; los registros previos quedan intactos. La app mantiene Firestore por usuario sin cambiar reglas ni ruta. Se verificó la sintaxis del módulo JavaScript; no hay suite de pruebas declarada.
