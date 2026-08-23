## Problema que permaneció después de la corrida 2

La segunda corrida resolvió la presentación de las unidades de medida y el
conteo de documentación pendiente, pero dejó dos criterios abiertos:

1. La instrucción no definía cuándo una carga debía clasificarse como
   `Requiere revisión`. La segunda prueba tomó la falta de ETD o ETA como
   criterio, pero no estaba definido si esa ausencia era relevante para el
   seguimiento ni cómo tratar información ambigua, estados ausentes o acciones
   sin contexto suficiente.
2. La planilla y la solicitud no proporcionaban una fecha de corte. Sin esa
   referencia temporal, interpretar una ETD o ETA como vencida, próxima o
   demorada implicaría agregar una conclusión que la fuente no contiene.

## Pieza de la instrucción modificada

Se amplió `prompts/system-prompt.md` con dos secciones operativas: `Cargas que
requieren revisión` y `Fecha de corte`. También se actualizó
`prompts/user-prompt.md` para recordar la aplicación de los criterios de revisión
y distinguir las ejecuciones con fecha de corte de aquellas que no la incluyen.

## Reglas nuevas incorporadas

- Clasificar una carga como `Requiere revisión` solo si falta una ETD o ETA
  relevante para el seguimiento, existe información ambigua o contradictoria,
  falta el estado logístico o documental, o una acción pendiente no tiene
  información suficiente para determinar su situación.
- Evaluar esos criterios únicamente con la información de la fuente.
- No clasificar automáticamente una carga como `Requiere revisión` solo porque
  tenga una acción pendiente.
- Informar en el resumen la cantidad y las referencias de las cargas que
  requieren revisión.
- Cuando no haya fecha de corte, reproducir las ETD y ETA sin comparaciones
  temporales y evitar los términos `vencido`, `atrasado`, `próximo`, `demorado`
  y `fuera de término`.
- Cuando se proporcione una fecha de corte, usarla únicamente como referencia
  temporal, sin reemplazar, ajustar ni modificar las fechas originales y sin
  inferir demoras u otros estados no informados por la fuente.

## Resultado esperado en la tercera corrida

La tercera corrida debería producir un listado de cargas que requieren revisión
basado en condiciones explícitas y justificables con la fuente, sin incluirlas
por el solo hecho de tener acciones pendientes. Como el archivo de prueba no
aporta una fecha de corte, la salida debería conservar las ETD y ETA informadas
sin calificarlas temporalmente. Esto permitirá diferenciar datos realmente
ambiguos o insuficientes de acciones operativas que ya cuentan con contexto.

Esta es la segunda y última iteración de mejora de la instrucción.
