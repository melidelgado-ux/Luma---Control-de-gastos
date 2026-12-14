# Memoria del proyecto

Este directorio permite retomar trabajo con poco contexto. El código y la configuración siguen siendo la fuente de verdad.

## Mapa

- [`reglas.md`](reglas.md): restricciones y prácticas comprobadas.
- [`design.md`](design.md): mapa de pantallas, lógica y datos observados.
- [`convenciones.md`](convenciones.md): estructura técnica y comandos disponibles.
- [`decisiones.md`](decisiones.md) y `decisions/`: decisiones duraderas con su evidencia.
- `state/`: índice y notas por tarea activa.
- `gotchas/`: problemas reproducibles con solución comprobada.
- `logs/`: resúmenes breves de cambios relevantes, nunca transcripciones.
- [`../design.md`](../design.md): dirección visual del producto.

## Uso y mantenimiento

Al empezar una tarea, consulta `reglas.md`, `state/README.md` y los archivos de implementación afectados. Abre los demás documentos solo cuando sean relevantes.

Separa observación, propuesta y decisión aprobada. No conviertas una nota pendiente en autorización para implementar. Al cerrar una tarea, quita su entrada de `state/README.md`; conserva el log si ayuda a entender una decisión futura.

No registres secretos, credenciales ni datos financieros personales.
