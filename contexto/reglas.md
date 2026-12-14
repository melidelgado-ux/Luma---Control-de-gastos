# Reglas del proyecto

## Hechos de implementación

- Es una aplicación web estática sin `package.json`, gestor de paquetes ni proceso de build identificado.
- La interfaz está en `index.html`, los estilos en `styles.css` y la lógica en `app.js`.
- `app.js` importa Firebase JS SDK 10.12.5 como módulos ES desde `gstatic.com`.
- Firebase Authentication usa Google para entrar a un tablero persistente. La demo funciona solo en memoria y no se guarda en Firestore.
- Firestore guarda el estado de la app en `users/{uid}`. Las reglas limitan lectura y escritura a la sesión cuyo UID coincide con el ID del documento.
- Los cambios de estado se guardan en Firestore con un debounce de 250 ms; no se usa localStorage como persistencia activa. Se limpia una clave heredada del prototipo.
- La interfaz ofrece exportación de respaldo CSV.
- No se encontró configuración de tests, lint, build, CI ni scripts declarados.
- Repositorio remoto: [melidelgado-ux/Luma---Control-de-gastos](https://github.com/melidelgado-ux/Luma---Control-de-gastos), rama `main`; la conexión GitHub de Codex tiene permisos de escritura.

## Criterios para cambios

- Antes de tocar autenticación, persistencia o reglas, sigue el flujo de `app.js` y valida el efecto sobre cuentas existentes.
- Conserva el aislamiento por UID al cambiar rutas o modelo de datos.
- Trata el objeto de `firebase-config.js` como configuración cliente pública; nunca agregues claves privadas o tokens.
- No afirmes que un flujo Firebase funciona en producción sin comprobar el proyecto y una sesión real.
- No ejecutes comandos de proyecto supuestos. La app usa módulos ES y debe servirse por HTTP para que el navegador resuelva imports; no se documenta un servidor local concreto.
- No introduzcas migraciones, dependencias o herramientas de build sin una necesidad confirmada.
- Para publicar desde esta sesión, usa la integración GitHub y revisa primero el conjunto exacto de archivos y el commit resultante.

## Evidencia

Estas notas reflejan los archivos presentes al crear la memoria. Revisa `index.html`, `app.js`, `firebase-config.js` y `firestore.rules` antes de basarte en ellas para un cambio sensible.
