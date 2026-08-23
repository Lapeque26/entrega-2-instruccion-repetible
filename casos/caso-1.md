# Caso de prueba 1
## 1. Objetivo de la prueba

Evaluar cómo la instrucción actual genera una actualización semanal de envíos en
tránsito a partir de una planilla estructurada, sin completar ni estimar datos
ausentes, separando el estado logístico del documental y omitiendo información
financiera.

## 2. Archivo utilizado

`envios_en_transito_prueba_estructurada.xlsx` (hoja
`Seguimiento_estructurado`). El archivo se utilizó únicamente como fuente de
lectura y no fue modificado.

## 3. Salida generada

### OPIMPCN157MX

- Origen / destino: México / Panamá
- Cantidad: 1781
- ETD: 2026-08-26
- ETA: No informado
- Estado logístico: Retiro en origen pendiente
- Documentación: Permiso de embarque solicitado
- **Acción pendiente: Confirmar fecha de pickup**
- Observaciones: Carga lista. Falta confirmación del retiro en origen.

### OPIMPCN196AR

- Origen / destino: China / Argentina
- Cantidad: 2500
- ETD: No informado
- ETA: 2026-08-24
- Estado logístico: En tránsito
- Documentación: Documentación recibida
- **Acción pendiente: Confirmar arribo y liberación**
- Observaciones: ETA informada. No hay ETD registrada en la fuente.

### OPIMPCN227CL

- Origen / destino: China / Chile
- Cantidad: 2155
- ETD: 2026-08-23
- ETA: 2026-10-03
- Estado logístico: Pendiente de embarque
- Documentación: Documentación pendiente
- **Acción pendiente: Completar documentación y confirmar embarque**
- Observaciones: Permiso de embarque aún no confirmado.

### OPEXPAR228CL

- Origen / destino: Argentina / Chile
- Cantidad: 2
- ETD: 2026-08-21
- ETA: 2026-08-26
- Estado logístico: Pickup coordinado
- Documentación: Documentación completa
- **Acción pendiente: Confirmar retiro**
- Observaciones: Retiro coordinado; resta confirmar que la carga fue retirada.

### OPIMPCN231MI

- Origen / destino: China / Miami
- Cantidad: 180
- ETD: 2026-08-01
- ETA: 2026-08-12
- Estado logístico: Arribado
- Documentación: Documentación completa
- **Acción pendiente: Coordinar retiro en destino**
- Observaciones: Carga arribada. Retiro en proceso.

### OPEXPUY231MI

- Origen / destino: Uruguay / Miami
- Cantidad: 18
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

## 4. Dudas o ambigüedades detectadas

- La columna `Cantidad total` no informa una unidad de medida. Se conservaron
  los valores sin agregar una unidad.
- La planilla no incluye una fecha de corte o semana de referencia para la
  actualización.
- Se consideraron como documentación pendiente tanto el estado explícito
  `Documentación pendiente` como los permisos de embarque `solicitado` o
  `pedido`, ya que estos últimos no constan como recibidos o completos.
- Todas las cargas tienen contenido en `Acción pendiente`; por ese motivo, las
  seis se contabilizaron como cargas con acciones pendientes.
- Se consideró que una carga tiene información faltante o requiere revisión
  cuando carece de ETD o ETA. La fuente no define otros criterios para la
  categoría “requiera revisión”.
- Las fechas se presentan en formato ISO (`AAAA-MM-DD`) para evitar ambigüedad,
  manteniendo exactamente los valores de fecha registrados en la planilla.

## Observaciones de la prueba

La salida pudo generarse con los campos solicitados y sin usar información
financiera. Se mantuvieron separados los estados logísticos y documentales, se
marcaron las acciones pendientes en negrita y los datos de ETD o ETA ausentes se
indicaron como `No informado`. La principal decisión interpretativa fue incluir
los permisos solicitados o pedidos dentro del total de documentación pendiente;
convendría explicitar este criterio en una futura iteración de la instrucción.
