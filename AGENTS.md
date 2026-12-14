# Instrucciones del proyecto

## Identidad

Luma es una app web para organizar gastos, ingresos, cotizaciones y horas freelance, con exportación de datos para Google Sheets. La implementación observada usa HTML, CSS y JavaScript ES modules, con Firebase Authentication y Cloud Firestore.

## Fuentes de verdad

- La interfaz vive en `index.html`, `styles.css` y `app.js`.
- La configuración pública del SDK vive en `firebase-config.js`; no agregues credenciales privadas ahí.
- Las reglas de acceso de Firestore están en `firestore.rules`.
- El repositorio remoto es [melidelgado-ux/Luma---Control-de-gastos](https://github.com/melidelgado-ux/Luma---Control-de-gastos), rama `main`.
- La conexión de GitHub disponible en Codex tiene permiso de escritura para este repo; usa la integración para publicar cambios.
- La dirección visual y el mapa funcional están en [`design.md`](design.md) y [`contexto/design.md`](contexto/design.md).
- Lee [`contexto/reglas.md`](contexto/reglas.md) y [`contexto/README.md`](contexto/README.md) para convenciones y memoria.
- Decisiones duraderas: `contexto/decisiones.md` y `contexto/decisions/`.
- Trabajo activo: `contexto/state/`; problemas reproducibles: `contexto/gotchas/`; handoffs: `contexto/logs/`.

## Reglas permanentes

- Los archivos del proyecto son la fuente de verdad; el historial del chat no autoriza cambios.
- Distingue lo observado en código de propuestas y decisiones aprobadas.
- No guardes secretos, credenciales ni datos financieros reales en documentación o logs.
- No cambies el esquema de datos, autenticación o reglas de acceso sin revisar el impacto en cuentas existentes.
- No inventes scripts, tests, infraestructura ni estado de despliegue. No hay gestor de paquetes identificado.
- No hagas commit, push, despliegue ni migraciones sin autorización explícita.
- Antes de escribir en GitHub, revisa el conjunto completo de archivos y el commit; publicar en `main` puede disparar un despliegue asociado.

## Lectura mínima

1. `contexto/reglas.md` y el estado de la tarea, si existe.
2. Los archivos de implementación afectados.
3. `design.md`, `firestore.rules` o el resto de la documentación según el alcance.

## Cierre

Registra decisiones duraderas y cambios de contexto en los archivos correspondientes. Mantén `state/README.md` como índice de tareas activas y usa `contexto/logs/` para resúmenes breves, no transcripciones.
