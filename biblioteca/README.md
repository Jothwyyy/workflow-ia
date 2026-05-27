# Biblioteca de prompts

## Propósito

La carpeta `biblioteca/` concentra el componente operativo reutilizable del repositorio. Su propósito es transformar criterios generales de uso de IA en plantillas de trabajo concretas que puedan adaptarse a tareas técnicas específicas.

Mientras `docs/` explica principios y contexto, `biblioteca/` ofrece artefactos listos para ejecutar en conversaciones con asistentes IA. Por eso esta carpeta funciona como una librería de prompts, no como documentación narrativa principal.

## Organización

- `01-prompts-reutilizables.md`: plantillas base de uso general para análisis, revisión, documentación y organización de contexto.
- `02-prompts-debugging.md`: prompts orientados a diagnóstico y resolución de errores en código, terminal, dependencias o rutas.
- `03-prompts-refactorizacion.md`: prompts para mejorar estructura, legibilidad, modularidad y mantenimiento del código.
- `04-prompts-arquitectura.md`: prompts para definir estructura de proyectos, componentes, decisiones técnicas y escalabilidad.
- `05-prompts-documentacion.md`: prompts para generar, revisar o mejorar documentación técnica.
- `06-prompts-toubleshooting.md`: prompts para resolver problemas de entorno, herramientas, VS Code, WSL, despliegue y configuración.

## Estructura interna

La organización responde a categorías de trabajo, no a tecnologías concretas. Cada archivo agrupa prompts por intención operativa:

- prompts genéricos para análisis y organización;
- prompts para depurar errores de código;
- prompts para mejorar estructura o mantenibilidad;
- prompts para decisiones de diseño técnico;
- prompts para producir documentación;
- prompts para resolver fallos de entorno o herramienta.

Esta separación reduce ambigüedad al momento de elegir una plantilla y evita mezclar tareas de distinta naturaleza dentro del mismo documento.

## Patrón de diseño de los archivos

Los documentos de esta carpeta siguen un patrón relativamente estable:

- introducción del tipo de tarea;
- recomendaciones previas de uso;
- una serie de prompts en bloques de texto;
- breve explicación de cuándo aplicar cada prompt;
- cierre o conclusión del documento.

Cada prompt está pensado como plantilla parametrizable. No debe copiarse de forma literal sin reemplazar variables de contexto.

## Cómo usar esta carpeta

Cada archivo contiene plantillas en texto que deben completarse con el contexto real del proyecto. Antes de reutilizar un prompt, conviene ajustar:

- tecnología o herramienta involucrada;
- archivo, ruta o componente afectado;
- error o necesidad concreta;
- formato esperado de la respuesta.

En muchos casos también conviene añadir:

- versión del entorno o framework;
- comportamiento esperado;
- restricciones de implementación;
- fragmentos de código, error o configuración relevantes.

## Relación con el resto del repositorio

`biblioteca/` depende conceptualmente de `docs/`, porque muchas de sus prácticas presuponen los criterios de prompting, contexto y validación explicados allí. A su vez, puede apoyar la producción o mejora de contenidos en `pruebas/` cuando se documentan validaciones, errores o resultados de uso.

## Uso recomendado

Consulta esta carpeta cuando quieras trabajar con solicitudes más consistentes y menos improvisadas. La organización por categorías permite elegir rápidamente el tipo de prompt más adecuado según la tarea.

En términos prácticos, esta carpeta es la más útil cuando el objetivo no es estudiar el tema, sino ejecutar una interacción mejor estructurada con un asistente IA.
