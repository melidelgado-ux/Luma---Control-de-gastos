# Convenciones observadas

- La app usa HTML semántico con atributos `data-action`, `data-target` y `data-view` para conectar controles y navegación.
- Los estilos están en un único `styles.css`; las variables visuales se declaran en `:root`.
- `app.js` concentra estado, normalización de datos, renderizado, eventos, cálculos y persistencia.
- Firebase se inicializa en `initFirebase()`; los documentos se direccionan por `users/{uid}`.
- Las funciones `normalizeState`, `normalizeIncome`, `uniqueProjects` y `uniqueCategories` normalizan estructuras antes de renderizar o persistir.
- Los cambios de estado llaman a `saveState()` y luego actualizan la vista con `render()`.
- No hay scripts de npm ni comandos de validación declarados en el proyecto.

No se registran aquí recomendaciones futuras como si fueran convenciones existentes.
