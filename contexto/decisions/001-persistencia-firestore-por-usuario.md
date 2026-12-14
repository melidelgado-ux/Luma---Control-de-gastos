# Persistencia por usuario en Firestore

- **Estado:** observada en implementación actual.
- **Evidencia:** `app.js` guarda un objeto `state` en `users/{uid}` y `firestore.rules` exige autenticación y coincidencia entre UID y `userId`.
- **Consecuencia:** todo cambio de persistencia debe mantener el aislamiento entre cuentas y considerar los datos ya guardados.
- **Límite:** los archivos no documentan por sí solos cuándo ni por quién se aprobó esta arquitectura.
