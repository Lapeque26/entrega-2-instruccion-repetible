Diseño de una instrucción repetible con IA

Este repositorio documenta una entrega académica cuyo objetivo es diseñar, probar y mejorar una instrucción repetible para una tarea recurrente de trabajo.

La tarea elegida consiste en generar una actualización semanal de envíos en tránsito a partir de una planilla Excel estructurada.

Por razones de confidencialidad, el archivo utilizado para las pruebas fue anonimizado y no contiene precios, costos, condiciones comerciales, datos bancarios ni otra información financiera sensible.

Tarea recurrente

La actualización semanal de envíos utiliza información logística como:

referencia de carga;
origen;
destino;
cantidad;
ETD;
ETA;
estado logístico;
estado documental;
acción pendiente;
observaciones.

El objetivo es transformar esos datos en un resumen claro y uniforme que permita identificar rápidamente la situación de cada carga y las acciones pendientes.

Instrucción utilizada

La solución se divide en dos partes:

System prompt

Define el rol del asistente, las reglas de procesamiento, los límites de interpretación y el formato esperado de salida.

Se encuentra en:

prompts/system-prompt.md

User prompt

Es la instrucción reutilizable que se utilizaría cada semana junto con una nueva planilla de seguimiento.

Se encuentra en:

prompts/user-prompt.md

Reglas principales

La instrucción final establece que la IA debe:

utilizar únicamente la información presente en la fuente;
no inventar ni completar datos faltantes;
no estimar ETD ni ETA;
indicar No informado cuando corresponda;
mantener separados el estado logístico y el estado documental;
destacar las acciones pendientes;
no inferir unidades de medida;
ignorar información financiera;
no modificar el Excel original;
utilizar criterios explícitos para determinar qué documentación está pendiente;
utilizar criterios definidos para identificar cargas que requieren revisión;
no interpretar una fecha como vencida, atrasada, próxima o demorada si no se proporciona una fecha de corte.
Formato de salida

Cada carga se presenta con una estructura uniforme:

referencia;
origen / destino;
cantidad;
ETD;
ETA;
estado logístico;
documentación;
acción pendiente;
observaciones.

Al final se genera un resumen semanal con:

cantidad total de cargas;
cargas con acciones pendientes;
cargas con documentación pendiente;
cargas que requieren revisión.
Casos de prueba

La misma planilla anonimizada fue utilizada en tres corridas para evaluar cómo evolucionaba la instrucción.

Corrida 1

La primera versión generó correctamente la actualización, pero dejó dos ambigüedades:

las cantidades aparecían sin unidad de medida;
el criterio para considerar documentación pendiente no estaba definido de forma explícita.

Resultado completo:

casos/caso-1.md

Iteración 1

A partir de la primera corrida se modificaron el system prompt y el user prompt.

Se incorporaron reglas para:

aclarar cuando la unidad de medida no está informada;
evitar inferir unidades;
definir exactamente qué estados se consideran documentación pendiente.

La mejora se documenta en:

iteraciones/iteracion-1.md

Corrida 2

La segunda ejecución mostró que las mejoras anteriores funcionaban correctamente.

Las cantidades comenzaron a mostrar (unidad no informada) cuando correspondía y el conteo de documentación pendiente dejó de depender de una interpretación de la IA.

Sin embargo, todavía quedaban dos criterios abiertos:

cuándo una carga debía clasificarse como Requiere revisión;
cómo interpretar fechas si no existía una fecha de corte.

Resultado completo:

casos/caso-2.md

Iteración 2

En la segunda mejora se incorporaron criterios específicos para:

definir cuándo una carga requiere revisión;
evitar clasificar automáticamente una carga como problema solo porque tenga una acción pendiente;
utilizar una fecha de corte únicamente cuando sea proporcionada;
evitar interpretar fechas como vencidas, demoradas o próximas sin una referencia temporal.

La mejora se documenta en:

iteraciones/iteracion-2.md

Corrida 3

La tercera corrida utilizó la versión final de la instrucción.

El resultado mostró una estructura consistente y reproducible:

no se inventaron datos;
las unidades faltantes se informaron expresamente;
ETD y ETA se conservaron según la fuente;
estado logístico y documental permanecieron separados;
el criterio de documentación pendiente fue aplicado de forma consistente;
las cargas que requerían revisión fueron identificadas mediante reglas explícitas;
no se hicieron interpretaciones temporales sin fecha de corte.

Resultado completo:

casos/caso-3.md

Estructura del repositorio
.
├── README.md
├── envios_en_transito_prueba_estructurada.xlsx
├── prompts
│   ├── system-prompt.md
│   └── user-prompt.md
├── casos
│   ├── caso-1.md
│   ├── caso-2.md
│   └── caso-3.md
└── iteraciones
    ├── iteracion-1.md
    └── iteracion-2.md
Resultado final

Las tres ejecuciones permitieron transformar una instrucción inicial relativamente general en una instrucción más precisa y repetible.

Las dos iteraciones de mejora surgieron de problemas observados durante las pruebas y no de supuestos previos. Esto permitió definir con mayor claridad cómo tratar datos faltantes, unidades de medida, documentación pendiente, cargas que requieren revisión y fechas sin referencia temporal.

El resultado final puede reutilizarse en futuras actualizaciones semanales manteniendo una estructura uniforme y evitando que la IA complete o interprete información que no se encuentra en la fuente.
