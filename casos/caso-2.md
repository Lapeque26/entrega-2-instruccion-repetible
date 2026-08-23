# Caso de prueba 2
## 1. Objetivo de la segunda corrida

Evaluar la actualización semanal de envíos en tránsito después de la Iteración
1, verificando especialmente el tratamiento explícito de las unidades de medida
y la aplicación del criterio definido para contabilizar documentación
pendiente.

## 2. Archivo utilizado

`envios_en_transito_prueba_estructurada.xlsx` (hoja
`Seguimiento_estructurado`). El archivo se utilizó únicamente como fuente de
lectura y no fue modificado.

## 3. Salida generada

### OPIMPCN157MX

- Origen / destino: México / Panamá
- Cantidad: 1781 (unidad no informada)
- ETD: 2026-08-26
- ETA: No informado
- Estado logístico: Retiro en origen pendiente
- Documentación: Permiso de embarque solicitado
- **Acción pendiente: Confirmar fecha de pickup**
- Observaciones: Carga lista. Falta confirmación del retiro en origen.

### OPIMPCN196AR

- Origen / destino: China / Argentina
- Cantidad: 2500 (unidad no informada)
- ETD: No informado
- ETA: 2026-08-24
- Estado logístico: En tránsito
- Documentación: Documentación recibida
- **Acción pendiente: Confirmar arribo y liberación**
- Observaciones: ETA informada. No hay ETD registrada en la fuente.

### OPIMPCN227CL

- Origen / destino: China / Chile
- Cantidad: 2155 (unidad no informada)
- ETD: 2026-08-23
- ETA: 2026-10-03
- Estado logístico: Pendiente de embarque
- Documentación: Documentación pendiente
- **Acción pendiente: Completar documentación y confirmar embarque**
- Observaciones: Permiso de embarque aún no confirmado.

### OPEXPAR228CL

- Origen / destino: Argentina / Chile
- Cantidad: 2 (unidad no informada)
- ETD: 2026-08-21
- ETA: 2026-08-26
- Estado logístico: Pickup coordinado
- Documentación: Documentación completa
- **Acción pendiente: Confirmar retiro**
- Observaciones: Retiro coordinado; resta confirmar que la carga fue retirada.

### OPIMPCN231MI

- Origen / destino: China / Miami
- Cantidad: 180 (unidad no informada)
- ETD: 2026-08-01
- ETA: 2026-08-12
- Estado logístico: Arribado
- Documentación: Documentación completa
- **Acción pendiente: Coordinar retiro en destino**
- Observaciones: Carga arribada. Retiro en proceso.

### OPEXPUY231MI

- Origen / destino: Uruguay / Miami
- Cantidad: 18 (unidad no informada)
- ETD: 2026-08-27
- ETA: No informado
- Estado logístico: Pendiente ingreso a depósito
- Documentación: Permiso de embarque pedido
- **Acción pendiente: Confirmar ingreso a depósito y nueva salida**
- Observaciones: Luego del ingreso a depósito se debe confirmar la nueva salida.

### Resumen semanal

- Cantidad total de cargas: 6
- Cargas con acciones pendientes: 6
- Cargas con documentación pendiente: 3
  (`OPIMPCN157MX`, `OPIMPCN227CL` y `OPEXPUY231MI`)
- Cargas con información faltante o que requiera revisión: 3
  (`OPIMPCN157MX`, `OPIMPCN196AR` y `OPEXPUY231MI`)

## 4. Comparación respecto de la corrida 1

- Las seis cantidades ahora indican expresamente `(unidad no informada)`, ya
  que la fuente no contiene una unidad de medida. En la primera corrida solo se
  mostraban los valores numéricos.
- El total de documentación pendiente continúa siendo 3, pero ya no depende de
  una interpretación: corresponde exactamente a los estados `Documentación
  pendiente`, `Permiso de embarque solicitado` y `Permiso de embarque pedido`
  definidos después de la primera prueba.
- Los demás datos y los totales no cambiaron porque se utilizó la misma fuente
  y no se estimaron ni se agregaron fechas, estados o acciones.

## 5. Dudas o problemas que todavía permanezcan

- La fuente sigue sin informar una unidad de medida para ninguna cantidad. La
  nueva regla permite mostrar esta ausencia, pero no la resuelve en el origen.
- La planilla no incluye una fecha de corte o semana de referencia para la
  actualización.
- La instrucción aún no define todos los criterios de la categoría “cargas con
  información faltante o que requiera revisión”. En esta corrida se incluyeron
  las tres cargas a las que les falta ETD o ETA.
- La instrucción no establece condiciones adicionales para determinar si una
  acción dejó de estar pendiente. Se contabilizaron las seis cargas porque
  todas tienen un valor explícito en `Acción pendiente`.

## Observaciones de la prueba

La mejora eliminó la ambigüedad de presentación de las cantidades y volvió
reproducible el conteo de documentación pendiente. No se asumieron unidades ni
se infirieron ETD, ETA, estados o acciones. Los estados logísticos y
documentales se conservaron en campos separados, y la ausencia de fechas se
indicó como `No informado`. Como posible mejora futura, convendría definir de
forma cerrada los criterios para las cargas que requieren revisión y para el
conteo de acciones pendientes.
