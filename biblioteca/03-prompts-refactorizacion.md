# Prompts de refactorización

## Introducción

Este documento reúne prompts reutilizables para solicitar apoyo de asistentes de inteligencia artificial en tareas de **refactorización**. La refactorización consiste en mejorar la estructura interna del código sin modificar su comportamiento externo.

El objetivo de estos prompts es ayudar a mejorar legibilidad, organización, mantenibilidad, modularidad, rendimiento y calidad general del código, manteniendo siempre la lógica funcional original del proyecto.

---

## Recomendaciones de uso

Antes de solicitar una refactorización, es importante proporcionar contexto suficiente para que el asistente comprenda el propósito del código.

Se recomienda incluir:

- Archivo o componente a refactorizar.
- Lenguaje o framework utilizado.
- Propósito del código.
- Problema detectado.
- Restricciones del proyecto.
- Comportamiento que debe conservarse.
- Criterios de mejora esperados.
- Código completo o fragmento relevante.

También es importante indicar explícitamente que la lógica funcional no debe cambiar, a menos que se solicite lo contrario.

---

## Prompt base para refactorización general

```text
Actúa como desarrollador especializado en refactorización de código.

Necesito refactorizar el siguiente código sin cambiar su comportamiento original.

Contexto:

- Proyecto: [nombre del proyecto]
- Lenguaje: [lenguaje]
- Framework: [framework]
- Archivo: [ruta del archivo]
- Propósito del código: [explicar propósito]

Código actual:

[pegar código]

Objetivos de la refactorización:

1. Mejorar legibilidad.
2. Reducir duplicación.
3. Mejorar organización.
4. Mantener el mismo comportamiento.
5. Respetar la estructura del proyecto.

Necesito que entregues:
1. Diagnóstico breve del código actual.
2. Código refactorizado.
3. Explicación de los cambios realizados.
4. Riesgos o consideraciones.
5. Forma de verificar que el comportamiento no cambió.
```

### Uso recomendado

Este prompt sirve como plantilla principal para solicitar mejoras generales de código.

---

## Prompt para refactorización de componentes Astro

```text
Actúa como desarrollador frontend especializado en Astro.

Necesito refactorizar el siguiente componente `.astro` sin cambiar su comportamiento visual ni funcional.

Archivo:

[ruta del componente]

Código actual:

[pegar código]

Contexto del proyecto:

- Uso de layouts: [sí/no]
- Uso de componentes reutilizables: [sí/no]
- Uso de props: [sí/no]
- Estilos actuales: [globales, scoped, externos, inline]
- Restricciones: [restricciones]

Objetivos:
1. Mejorar legibilidad del componente.
2. Separar responsabilidades si es necesario.
3. Revisar uso de props.
4. Mejorar organización del HTML, CSS o lógica.
5. Mantener compatibilidad con Astro.

Entrega:
1. Código refactorizado.
2. Explicación de cambios.
3. Posibles mejoras adicionales.
4. Verificación recomendada.
```

### Uso recomendado

Este prompt es útil para componentes `.astro`, layouts, páginas y secciones del portafolio.

---

## Prompt para refactorización de JavaScript

```text
Actúa como desarrollador JavaScript especializado en código limpio.

Refactoriza el siguiente código JavaScript manteniendo su comportamiento original.

Código:

[pegar código]

Contexto:

- Archivo: [ruta]
- Uso del código: [frontend, backend, script, componente]
- Problema actual: [duplicación, complejidad, nombres poco claros, etc.]

Criterios:
1. Mejorar nombres de variables y funciones.
2. Reducir código repetido.
3. Mejorar claridad.
4. Evitar cambios innecesarios.
5. Mantener compatibilidad con el entorno actual.

Devuelve:
1. Código refactorizado.
2. Explicación breve.
3. Diferencias principales.
4. Pruebas recomendadas.
```

### Uso recomendado

Este prompt funciona para scripts de comportamiento, funciones auxiliares, validaciones o lógica de interfaz.

---

## Prompt para refactorización de TypeScript

```text
Actúa como desarrollador TypeScript especializado en tipado y mantenibilidad.

Refactoriza el siguiente código TypeScript sin cambiar su comportamiento.

Archivo:

[ruta del archivo]

Código:

[pegar código]

Contexto:

- Framework o entorno: [Astro, React, Node, etc.]
- Tipos existentes: [describir si aplica]
- Problema detectado: [describir problema]

Objetivos:
1. Mejorar tipado.
2. Reducir ambigüedad.
3. Extraer tipos reutilizables si conviene.
4. Mejorar legibilidad.
5. Mantener compatibilidad con el proyecto.

Entrega:
1. Código refactorizado.
2. Explicación de tipos agregados o modificados.
3. Riesgos potenciales.
4. Validaciones recomendadas.
```

### Uso recomendado

Este prompt es útil para archivos de configuración, schemas, utilidades o componentes con TypeScript.

---

## Prompt para mejorar legibilidad

```text
Actúa como revisor de código enfocado en legibilidad.

Analiza el siguiente código y propón mejoras para que sea más claro y fácil de entender.

Código:

[pegar código]

Necesito que revises:
1. Nombres de variables y funciones.
2. Organización del código.
3. Comentarios necesarios.
4. Código repetido o confuso.
5. Separación de bloques lógicos.

No cambies la lógica funcional.
Entrega el código mejorado y una explicación breve de cada cambio.
```

### Uso recomendado

Este prompt sirve cuando el código funciona, pero es difícil de leer o mantener.

---

## Prompt para reducir duplicación

```text
Actúa como desarrollador especializado en eliminar duplicación de código.

Analiza el siguiente código:

[pegar código]

Identifica:
1. Fragmentos repetidos.
2. Funciones o componentes que podrían reutilizarse.
3. Patrones similares.
4. Posibles abstracciones.

Después, propón una refactorización que:
- reduzca duplicación;
- mantenga el comportamiento original;
- mejore la mantenibilidad;
- no agregue complejidad innecesaria.

Entrega el código refactorizado y explica la decisión tomada.
```

### Uso recomendado

Este prompt es útil cuando existen estructuras repetidas en componentes, funciones, estilos o documentación.

---

## Prompt para modularizar código

```text
Actúa como arquitecto frontend especializado en modularización.

Tengo el siguiente código que quiero dividir en partes más reutilizables:

[pegar código]

Contexto del proyecto:

- Framework: [framework]
- Carpeta actual: [ruta]
- Objetivo del módulo o componente: [objetivo]
- Restricciones: [restricciones]

Necesito que propongas una modularización considerando:
1. Qué partes deberían separarse.
2. Qué archivos nuevos podrían crearse.
3. Qué responsabilidades tendría cada archivo.
4. Cómo se conectarían entre sí.
5. Qué cambios mínimos aplicar primero.

No generes una solución excesivamente compleja.
```

### Uso recomendado

Este prompt sirve para dividir componentes grandes, separar lógica, crear utilidades o mejorar arquitectura de carpetas.

---

## Prompt para refactorización de estilos

```text
Actúa como desarrollador frontend especializado en CSS y organización visual.

Analiza los siguientes estilos:

[pegar CSS o estilos del componente]

Contexto:

- Archivo: [ruta]
- Framework: [Astro, React, HTML/CSS, etc.]
- Tipo de estilos: [globales, scoped, módulos, inline]
- Problema actual: [duplicación, desorden, nombres, especificidad, etc.]

Necesito que:
1. Detectes reglas repetidas o innecesarias.
2. Propongas una mejor organización.
3. Mejores nombres de clases si aplica.
4. Mantengas el diseño visual original.
5. Indiques cómo verificar que no se rompió la interfaz.
```

### Uso recomendado

Este prompt es útil para mejorar estilos CSS sin cambiar el diseño final.

---

## Prompt para refactorización con enfoque en seguridad

```text
Actúa como desarrollador enfocado en seguridad de software.

Analiza el siguiente código y propón mejoras de seguridad sin cambiar su comportamiento principal.

Código:

[pegar código]

Contexto:

- Lenguaje o framework: [tecnología]
- Entrada de usuario involucrada: [sí/no]
- Manejo de datos sensibles: [sí/no]
- Uso de APIs o servicios externos: [sí/no]

Revisa:
1. Validación de entradas.
2. Manejo de errores.
3. Exposición de datos sensibles.
4. Dependencias o configuraciones riesgosas.
5. Buenas prácticas de seguridad.

Entrega:
1. Riesgos encontrados.
2. Código mejorado si aplica.
3. Explicación de cambios.
4. Recomendaciones adicionales.
```

### Uso recomendado

Este prompt debe usarse cuando el código interactúa con formularios, APIs, autenticación, datos de usuarios o configuraciones sensibles.

---

## Prompt para refactorización con enfoque en rendimiento

```text
Actúa como desarrollador especializado en optimización de rendimiento.

Analiza el siguiente código:

[pegar código]

Contexto:

- Framework: [framework]
- Archivo: [ruta]
- Problema observado: [lentitud, carga excesiva, repetición, etc.]

Necesito que identifiques:
1. Operaciones innecesarias.
2. Código que pueda simplificarse.
3. Posibles mejoras de rendimiento.
4. Riesgos de optimización prematura.
5. Forma de medir o verificar la mejora.

No cambies el comportamiento funcional del código.
```

### Uso recomendado

Este prompt sirve para revisar código que puede afectar carga, renderizado, procesamiento o experiencia del usuario.

---

## Prompt para validar una refactorización

```text
Actúa como revisor técnico.

Tengo esta versión original del código:

[pegar código original]

Y esta versión refactorizada:

[pegar código refactorizado]

Necesito que compares ambas versiones y verifiques:

1. Si mantienen el mismo comportamiento.
2. Si la refactorización mejora legibilidad o mantenibilidad.
3. Si se introdujo algún riesgo.
4. Si faltan pruebas.
5. Si conviene aceptar la refactorización o ajustarla.

Entrega una conclusión clara.
```

### Uso recomendado

Este prompt es útil antes de aceptar una refactorización generada por IA o propuesta por otra herramienta.

---

## Prompt para documentar una refactorización

```text
Actúa como redactor técnico.

Necesito documentar una refactorización realizada en el proyecto.

Información:

- Archivo modificado: [archivo]
- Problema original: [problema]
- Cambios aplicados: [cambios]
- Comportamiento conservado: [comportamiento]
- Beneficio obtenido: [beneficio]
- Validación realizada: [validación]

Genera una documentación breve en formato Markdown con:
1. Descripción de la refactorización.
2. Motivo del cambio.
3. Cambios principales.
4. Validación realizada.
5. Resultado final.
```

### Uso recomendado

Este prompt sirve para registrar cambios importantes en documentación, README, bitácoras o reportes de avance.

---

## Conclusión

Los prompts de refactorización permiten solicitar mejoras de código de forma controlada, evitando cambios innecesarios o alteraciones funcionales no deseadas. Al especificar el propósito del archivo, las restricciones y los criterios de mejora, los asistentes de IA pueden generar propuestas más útiles y alineadas con el proyecto.

Toda refactorización debe ser revisada, probada y documentada antes de integrarse al repositorio.
