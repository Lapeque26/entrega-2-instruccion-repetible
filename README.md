# Diseño de una instrucción repetible con IA

Este repositorio documentará el diseño de una instrucción repetible para generar
una actualización semanal de envíos en tránsito a partir de una planilla Excel
estructurada, sin modificar el archivo original.

## Alcance de la entrega

El proyecto documentará:

- la tarea recurrente elegida;
- un *system prompt*;
- un *user prompt*;
- un formato de salida estructurado;
- tres casos de prueba; y
- dos iteraciones de mejora.

La actualización semanal trabajará con los siguientes campos logísticos:

- referencia de carga;
- origen;
- destino;
- cantidad;
- ETD;
- ETA;
- estado logístico;
- documentación;
- acción pendiente; y
- observaciones.

## Criterios generales

La instrucción se diseñará para:

- no inventar fechas ni estados;
- no estimar ETD ni ETA;
- indicar **“No informado”** cuando falte información;
- separar el estado logístico del estado documental;
- destacar las acciones pendientes;
- no utilizar ni mostrar precios, costos o información financiera; y
- preservar la planilla original sin modificarla.

## Estructura

```text
.
├── README.md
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
```

En esta etapa se prepara únicamente la estructura documental y la descripción
inicial. El contenido detallado de los prompts, los casos y las iteraciones se
completará en etapas posteriores.
