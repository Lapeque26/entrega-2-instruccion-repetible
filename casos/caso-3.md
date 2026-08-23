# Caso de prueba 3
## 1. Objetivo de la tercera corrida

Evaluar la versión final de la instrucción después de las dos iteraciones de
mejora, verificando la reproducción fiel de los datos, el tratamiento de las
unidades y la aplicación de criterios explícitos para la documentación
pendiente y las cargas que requieren revisión.

## 2. Archivo utilizado

`envios_en_transito_prueba_estructurada.xlsx` (hoja
`Seguimiento_estructurado`). El archivo se utilizó únicamente como fuente de
lectura y no fue modificado. No se proporcionó una fecha de corte para esta
corrida.

## 3. Salida final generada

### OPIMPCN157MX

- Origen / destino: México / Panamá
- Cantidad: 1781 (unidad no informada)
- ETD: 08-26-26
- ETA: No informado
- Estado logístico: Retiro en origen pendiente
- Documentación: Permiso de embarque solicitado
- **Acción pendiente: Confirmar fecha de pickup**
- Observaciones: Carga lista. Falta confirmación del retiro en origen.

### OPIMPCN196AR

- Origen / destino: China / Argentina
- Cantidad: 2500 (unidad no informada)
- ETD: No informado
- ETA: 08-24-26
- Estado logístico: En tránsito
- Documentación: Documentación recibida
- **Acción pendiente: Confirmar arribo y liberación**
- Observaciones: ETA informada. No hay ETD registrada en la fuente.

### OPIMPCN227CL

- Origen / destino: China / Chile
- Cantidad: 2155 (unidad no informada)
- ETD: 08-23-26
- ETA: 10-03-26
- Estado logístico: Pendiente de embarque
- Documentación: Documentación pendiente
- **Acción pendiente: Completar documentación y confirmar embarque**
- Observaciones: Permiso de embarque aún no confirmado.

### OPEXPAR228CL

- Origen / destino: Argentina / Chile
- Cantidad: 2 (unidad no informada)
- ETD: 08-21-26
- ETA: 08-26-26
- Estado logístico: Pickup coordinado
- Documentación: Documentación completa
- **Acción pendiente: Confirmar retiro**
- Observaciones: Retiro coordinado; resta confirmar que la carga fue retirada.

### OPIMPCN231MI

- Origen / destino: China / Miami
- Cantidad: 180 (unidad no informada)
- ETD: 08-01-26
- ETA: 08-12-26
- Estado logístico: Arribado
- Documentación: Documentación completa
- **Acción pendiente: Coordinar retiro en destino**
- Observaciones: Carga arribada. Retiro en proceso.

### OPEXPUY231MI

- Origen / destino: Uruguay / Miami
- Cantidad: 18 (unidad no informada)
- ETD: 08-27-26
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
- Cargas que requieren revisión: 1 (`OPIMPCN196AR`)

`OPIMPCN196AR` requiere revisión porque figura en tránsito y no tiene ETD; esa
ausencia es relevante para el seguimiento de una carga que ya está en tránsito.
Las acciones pendientes de las otras cargas tienen una situación identificable
en sus estados u observaciones y, por sí solas, no motivaron su clasificación
para revisión. Las ETA ausentes de `OPIMPCN157MX` y `OPEXPUY231MI` no se
consideraron relevantes en esta corrida porque ambas cargas se encuentran en
etapas previas a la salida según sus estados y acciones informados.

## 4. Comparación con las corridas 1 y 2

- Frente a la corrida 1, las cantidades ya no se muestran como números sin
  contexto: se aclara que la unidad no está informada, sin incorporar una unidad
  supuesta.
- Al igual que en la corrida 2, el resumen contabiliza 3 cargas con
  documentación pendiente mediante los tres estados definidos en la
  instrucción final.
- La corrida 2 agrupó 3 cargas por tener ETD o ETA ausente. En esta corrida se
  aplicó el criterio de relevancia incorporado en la segunda iteración y solo
  `OPIMPCN196AR` requiere revisión.
- Las fechas se reproducen con el formato visible de la fuente y no se realizan
  comparaciones temporales, ya que esta corrida no tiene fecha de corte.

## 5. Verificación de las mejoras incorporadas

- Las seis cantidades incluyen `(unidad no informada)` porque la planilla no
  contiene una unidad de medida; no se agregó ninguna unidad por inferencia.
- Las ETD y ETA disponibles conservan los valores y el formato `MM-DD-AA` de la
  fuente. Las fechas ausentes se indican como `No informado`.
- Los estados logísticos y documentales permanecen en campos separados.
- Las cargas contabilizadas con documentación pendiente coinciden exactamente
  con `Documentación pendiente`, `Permiso de embarque pedido` y `Permiso de
  embarque solicitado`.
- La clasificación para revisión se fundamenta en un criterio expreso de la
  instrucción y no en la mera presencia de una acción pendiente.
- Ante la ausencia de una fecha de corte, la salida no asigna calificaciones
  temporales a las ETD ni a las ETA.
- No se incorporaron fechas, estados, acciones ni información financiera ajenos
  a la fuente.

## 6. Conclusión final sobre la consistencia y repetibilidad de la instrucción

La instrucción final produce una estructura uniforme para las seis cargas y
resuelve las ambigüedades observadas en las corridas anteriores. Las reglas de
unidad, documentación pendiente, revisión y fecha de corte permiten repetir el
procesamiento sin completar datos ausentes ni convertir automáticamente las
acciones pendientes en alertas de revisión. Con una entrada equivalente, los
criterios definidos permiten obtener el mismo formato y los mismos conteos a
partir de la información explícita de la fuente.
