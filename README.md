# workflow-ia

## Propósito del repositorio

`workflow-ia` es un repositorio de conocimiento técnico en formato Markdown. No está diseñado como aplicación ejecutable ni como paquete de software, sino como una base documental para registrar criterios, prácticas y recursos relacionados con trabajo asistido por inteligencia artificial en entornos de desarrollo.

Su función principal es concentrar tres tipos de activos:

- documentación conceptual y metodológica sobre asistentes IA;
- biblioteca de prompts reutilizables para tareas técnicas recurrentes;
- evidencia de validación de herramientas integradas en Visual Studio Code.

## Estructura técnica

- `docs/`: documentación base sobre asistentes IA, optimización de prompts, uso estratégico de modelos y capacidades de extensiones en VS Code.
- `biblioteca/`: colección de prompts reutilizables organizados por tipo de tarea.
- `pruebas/`: evidencias de validación de herramientas como GitHub Copilot y Qodo, con capturas de pantalla y un archivo JavaScript de prueba.

La relación entre estas carpetas es funcional:

- `docs/` define el marco conceptual y operativo del workflow.
- `biblioteca/` traduce ese marco en plantillas reutilizables de interacción con asistentes IA.
- `pruebas/` conserva evidencia concreta de uso y validación de herramientas mencionadas en la documentación.

## Naturaleza del contenido

La mayor parte del repositorio consiste en documentos Markdown de tipo explicativo. Los archivos están organizados como piezas de lectura independientes, pero temáticamente conectadas. No hay módulos de código, servicios, scripts de automatización ni configuraciones de build que actúen como fuente de verdad del proyecto.

El único archivo de código real dentro del repositorio es `pruebas/test-copilot.js`, utilizado como artefacto mínimo de demostración durante la validación de autocompletado y análisis de herramientas IA. No representa una base de aplicación ni una utilidad compartida.

## Alcance de uso

Este repositorio puede utilizarse como:

- revisar conceptos y criterios de uso de asistentes IA;
- reutilizar prompts según el tipo de tarea;
- documentar validaciones de herramientas dentro del entorno de desarrollo;
- mantener evidencia organizada del workflow asistido.

En términos prácticos, sirve como material de consulta, apoyo académico, referencia para redacción técnica y base para futuras sesiones de trabajo asistido.

## Punto de entrada recomendado

Para entender el repositorio desde su capa más estructural:

1. Empieza por `docs/` para obtener el contexto conceptual del workflow.
2. Continúa con `biblioteca/` si necesitas aplicar ese contexto mediante prompts reutilizables.
3. Consulta `pruebas/` cuando necesites evidencia documental del uso real de herramientas como GitHub Copilot y Qodo.

## Criterios editoriales observables

El repositorio mantiene una convención homogénea:

- redacción en español;
- estructura por secciones `##`;
- tono explicativo y técnico;
- uso de ejemplos o plantillas cuando el archivo lo requiere;
- separación entre contenido conceptual, operativo y de evidencia.
