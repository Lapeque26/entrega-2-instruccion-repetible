# Iteración 1
## Qué falló en la primera prueba

La primera ejecución permitió generar la actualización, pero expuso dos
ambigüedades de la instrucción:

1. La columna `Cantidad total` contenía valores numéricos sin una unidad de
   medida. La salida conservó esos valores, pero no aclaró que la unidad no
   estaba informada ni existía una regla que impidiera asumirla.
2. La instrucción no enumeraba los estados que debían contarse como
   documentación pendiente. Para preparar el resumen fue necesario interpretar
   que los permisos `pedido` y `solicitado` todavía estaban pendientes.

## Pieza de la instrucción modificada

Se reemplazó el contenido preliminar de `prompts/system-prompt.md` por una
instrucción operativa que define las reglas de procesamiento, el tratamiento de
cantidades y unidades, el criterio de documentación pendiente y el formato de
salida. También se convirtió `prompts/user-prompt.md` en una solicitud
reutilizable que remite explícitamente a esas reglas.

## Reglas agregadas

- Mostrar la unidad junto con la cantidad cuando esté presente en la fuente.
- Cuando haya un valor pero no una unidad, escribir
  `Cantidad: [valor] (unidad no informada)`.
- No asumir ni inferir unidades de medida.
- Si faltan tanto la cantidad como la unidad, escribir
  `Cantidad: No informado (unidad no informada)`.
- Contar como documentación pendiente únicamente los estados
  `Documentación pendiente`, `Permiso de embarque pedido` y
  `Permiso de embarque solicitado`.
- No clasificar otros estados documentales como pendientes, salvo indicación
  expresa de la fuente, ni deducirlos de otros campos.

## Cambio esperado en la siguiente ejecución

La próxima salida debería hacer visible la ausencia de unidad en cada cantidad
que corresponda, sin agregar una unidad supuesta. Además, el total de cargas con
documentación pendiente debería poder reproducirse de manera consistente y sin
interpretaciones: solo incluirá los tres estados definidos o cualquier otro
estado que la fuente marque expresamente como pendiente.
