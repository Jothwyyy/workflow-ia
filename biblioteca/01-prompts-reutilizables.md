# Prompts reutilizables

## Introducción

Este documento reúne una serie de prompts reutilizables para apoyar el desarrollo asistido por inteligencia artificial dentro del proyecto. Su objetivo es proporcionar plantillas base que puedan adaptarse a distintas tareas técnicas, como análisis de requerimientos, explicación de conceptos, generación de ideas, revisión de archivos, organización de contexto y apoyo general en programación o documentación.

Los prompts reutilizables permiten mantener una forma de trabajo más ordenada, reducen la improvisación y ayudan a obtener respuestas más consistentes por parte de los asistentes de IA.

---

## Recomendaciones de uso

Antes de utilizar cualquiera de los prompts, se recomienda reemplazar los campos entre corchetes con la información real del proyecto.

Ejemplo:

```text
[tecnología]
[archivo]
[objetivo]
[restricciones]
```

También es importante proporcionar suficiente contexto técnico para evitar respuestas genéricas o poco precisas.

---

## Prompt base para análisis técnico

```text
Actúa como un asistente técnico especializado en desarrollo de software.

Estoy trabajando en un proyecto con las siguientes características:

- Proyecto: [nombre del proyecto]
- Tecnología principal: [tecnología o framework]
- Entorno de desarrollo: [sistema operativo, editor o herramienta]
- Objetivo actual: [describe lo que quieres lograr]

Necesito que analices la siguiente situación:

[describe el problema, tarea o requerimiento]

Responde con:
1. Explicación clara del problema o tarea.
2. Recomendaciones técnicas.
3. Pasos sugeridos para continuar.
4. Posibles riesgos o consideraciones.
```

### Uso recomendado

Este prompt puede utilizarse cuando se necesita obtener una visión general sobre un problema técnico antes de comenzar a implementar una solución.

---

## Prompt base para explicar un concepto técnico

```text
Actúa como un profesor de Tecnologías de la Información.

Explícame el siguiente concepto de forma clara y técnica, pero entendible para un estudiante:

[concepto]

Contexto donde lo estoy usando:

[describe el proyecto, materia o situación]

Incluye:
1. Definición.
2. Funcionamiento general.
3. Ejemplo práctico relacionado con desarrollo de software.
4. Errores comunes o confusiones frecuentes.
5. Aplicación dentro de un proyecto real.
```

### Uso recomendado

Este prompt es útil para comprender conceptos antes de documentarlos o aplicarlos en el proyecto.

---

## Prompt base para revisar un archivo

```text
Actúa como un desarrollador especializado en revisión técnica de código y documentación.

Analiza el siguiente archivo:

Nombre del archivo: [nombre del archivo]
Ubicación dentro del proyecto: [ruta del archivo]
Propósito esperado: [explica para qué sirve]

Contenido:

[pegar contenido del archivo]

Necesito que revises:
1. Si el archivo cumple con su propósito.
2. Si la estructura es clara.
3. Si existen errores, inconsistencias o mejoras posibles.
4. Si la redacción, nombres o formato pueden mejorarse.
5. Qué cambios recomiendas aplicar.
```

### Uso recomendado

Este prompt puede usarse para revisar archivos Markdown, componentes, configuraciones o scripts antes de hacer commit.

---

## Prompt base para organizar contexto de proyecto

```text
Actúa como un asistente técnico para organización de contexto.

Necesito resumir el estado actual de mi proyecto para continuar trabajando sin perder información importante.

Contexto disponible:

[pegar notas, decisiones, estructura de carpetas, tareas realizadas o pendientes]

Organiza la información en las siguientes secciones:

1. Objetivo general del proyecto.
2. Tecnologías utilizadas.
3. Estructura actual del repositorio.
4. Archivos importantes.
5. Decisiones técnicas tomadas.
6. Problemas resueltos.
7. Pendientes actuales.
8. Próximos pasos recomendados.
```

### Uso recomendado

Este prompt sirve para resumir conversaciones largas o preparar contexto antes de iniciar una nueva conversación con un asistente IA.

---

## Prompt base para generación de pasos de trabajo

```text
Actúa como un líder técnico de proyecto.

Estoy trabajando en la siguiente tarea:

[tarea]

Contexto del proyecto:

[contexto]

Necesito que dividas esta tarea en pasos claros y ordenados.

Responde con:
1. Lista de pasos.
2. Objetivo de cada paso.
3. Archivos o carpetas involucradas.
4. Resultado esperado.
5. Recomendación de commit para cada etapa, si aplica.
```

### Uso recomendado

Este prompt puede utilizarse para planificar tareas antes de empezar a modificar archivos.

---

## Prompt base para toma de decisiones técnicas

```text
Actúa como un arquitecto de software.

Necesito tomar una decisión técnica sobre:

[tema o decisión]

Opciones consideradas:

1. [opción 1]
2. [opción 2]
3. [opción 3]

Contexto del proyecto:

[contexto técnico]

Compara las opciones considerando:
- Ventajas.
- Desventajas.
- Complejidad.
- Escalabilidad.
- Mantenibilidad.
- Riesgos.
- Recomendación final.

Entrega la respuesta en una tabla comparativa y una conclusión breve.
```

### Uso recomendado

Este prompt es útil cuando se comparan tecnologías, estructuras, librerías, flujos de trabajo o decisiones de arquitectura.

---

## Prompt base para documentación de avance

```text
Actúa como redactor técnico.

Necesito documentar el avance realizado en el proyecto.

Información del avance:

- Tarea realizada: [tarea]
- Archivos modificados o creados: [archivos]
- Motivo del cambio: [motivo]
- Resultado obtenido: [resultado]
- Problemas encontrados: [problemas]
- Solución aplicada: [solución]

Genera una documentación breve en formato Markdown con:
1. Descripción del avance.
2. Cambios realizados.
3. Evidencia o resultado.
4. Consideraciones técnicas.
5. Próximos pasos.
```

### Uso recomendado

Este prompt sirve para registrar avances del proyecto, reportes de actividad o documentación interna.

---

## Prompt base para generar un commit

```text
Actúa como asistente de Git.

Con base en los siguientes cambios realizados:

[cambios]

Sugiere un mensaje de commit siguiendo Conventional Commits.

Indica:
1. Tipo de commit recomendado.
2. Mensaje de commit en inglés.
3. Mensaje de commit en español.
4. Justificación breve.
```

### Uso recomendado

Este prompt ayuda a mantener mensajes de commit consistentes y claros durante el desarrollo.

---

## Prompt base para resumir una conversación técnica

```text
Actúa como asistente de documentación técnica.

Resume esta conversación o contexto técnico para poder continuar en otro chat o documento.

Contenido a resumir:

[pegar conversación, notas o puntos importantes]

El resumen debe incluir:
1. Objetivo trabajado.
2. Decisiones tomadas.
3. Archivos creados o modificados.
4. Problemas encontrados.
5. Soluciones aplicadas.
6. Pendientes.
7. Próximo paso recomendado.
```

### Uso recomendado

Este prompt es útil cuando una conversación con IA se vuelve extensa y se necesita conservar solo la información esencial.

---

## Prompt base para validar una respuesta de IA

```text
Actúa como revisor técnico.

Evalúa la siguiente respuesta generada por IA:

[pegar respuesta]

Contexto del proyecto:

[contexto]

Necesito que revises:
1. Si la respuesta es técnicamente correcta.
2. Si hay posibles errores o alucinaciones.
3. Si falta información importante.
4. Si la solución propuesta es aplicable al proyecto.
5. Qué partes deberían verificarse manualmente.
```

### Uso recomendado

Este prompt ayuda a evitar aplicar respuestas generadas por IA sin revisión previa.

---

## Prompt base para mejorar redacción técnica

```text
Actúa como redactor técnico académico.

Mejora la redacción del siguiente texto sin cambiar su significado principal:

[pegar texto]

Requisitos:
- Mantener lenguaje formal.
- Mejorar claridad.
- Corregir ortografía y gramática.
- Conservar el enfoque técnico.
- No agregar información inventada.
- Entregar el resultado en formato Markdown.
```

### Uso recomendado

Este prompt puede utilizarse para mejorar documentos Markdown, reportes, conclusiones o explicaciones técnicas.

---

## Conclusión

Los prompts reutilizables permiten establecer una forma de trabajo más ordenada y consistente al utilizar asistentes de inteligencia artificial. Al contar con plantillas base, se reduce la improvisación, se mejora la calidad del contexto proporcionado y se obtienen respuestas más útiles para tareas técnicas.

Estas plantillas pueden adaptarse según el tipo de tarea, el modelo utilizado y el nivel de detalle requerido dentro del proyecto.
