# Acceso con Google y demo temporal

- **Estado:** decisión solicitada e implementada.
- **Acceso persistente:** Google es el único método para cargar o guardar el tablero de una cuenta.
- **Compatibilidad:** si una sesión anónima heredada sigue activa, el tablero no se abre hasta vincular Google. La vinculación conserva el UID y estado existente de Firebase; si la cuenta Google ya corresponde a otro usuario, se solicita ingresar con esa cuenta.
- **Demo:** abre datos de muestra en memoria. Las llamadas de guardado quedan bloqueadas mientras la demo está activa y los cambios se descartan al salir.
