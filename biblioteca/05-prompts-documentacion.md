# Prompts para documentación

## Introducción

Este documento reúne prompts reutilizables para apoyar la creación, revisión y mejora de documentación técnica mediante asistentes de inteligencia artificial. Su propósito es facilitar la redacción de archivos Markdown claros, ordenados y útiles dentro del proyecto.

Estos prompts pueden utilizarse para documentar investigaciones, configuraciones, flujos de trabajo, pruebas, decisiones técnicas, componentes, repositorios, errores resueltos y avances del desarrollo.

---

## Recomendaciones de uso

Antes de solicitar documentación a un asistente IA, se recomienda proporcionar:

- Objetivo del documento.
- Público al que va dirigido.
- Estructura esperada.
- Información técnica disponible.
- Archivos o capturas relacionadas.
- Nivel de detalle requerido.
- Restricciones de redacción.
- Formato de salida deseado.

También es importante indicar que no se debe inventar información fuera del contexto proporcionado.

---

## Prompt base para generar documentación técnica

```text
Actúa como redactor técnico especializado en documentación de software.

Necesito generar documentación en formato Markdown sobre el siguiente tema:

[tema]

Contexto:

[contexto del proyecto o tarea]

Objetivo del documento:

[objetivo]

Audiencia:

[audiencia]

La documentación debe incluir:

1. Introducción.
2. Objetivo.
3. Desarrollo técnico.
4. Pasos o explicación del proceso.
5. Consideraciones importantes.
6. Conclusión.

Requisitos:
- Usa lenguaje formal y claro.
- Organiza el contenido con títulos y subtítulos.
- No inventes información fuera del contexto proporcionado.
- Mantén un enfoque técnico y académico.
```

### Uso recomendado

Este prompt sirve como plantilla general para crear archivos Markdown de documentación técnica.

---

## Prompt para documentar una configuración

```text
Actúa como redactor técnico.

Necesito documentar la configuración de una herramienta dentro del proyecto.

Herramienta configurada:

[nombre de la herramienta]

Contexto:

[contexto]

Pasos realizados:

[lista de pasos]

Resultado obtenido:

[resultado]

Evidencias disponibles:

[rutas de imágenes o capturas]

Genera un documento Markdown con:

1. Introducción.
2. Objetivo de la configuración.
3. Herramienta utilizada.
4. Procedimiento realizado.
5. Validación de funcionamiento.
6. Evidencias.
7. Limitaciones detectadas.
8. Conclusión.

Usa las rutas de las imágenes exactamente como fueron proporcionadas.
```

### Uso recomendado

Este prompt es útil para documentar configuraciones de extensiones, entornos, herramientas IA, repositorios o despliegues.

---

## Prompt para documentar evidencias con imágenes

```text
Actúa como redactor técnico especializado en documentación con evidencias.

Necesito generar un archivo Markdown que documente pruebas realizadas usando imágenes.

Contexto de la prueba:

[contexto]

Las imágenes disponibles son:

[pegar lista exacta de rutas de imágenes]

Reglas:
- Usa únicamente las imágenes listadas.
- No inventes nombres de archivos.
- No cambies las rutas.
- Inserta las imágenes usando sintaxis Markdown.
- Cada imagen debe tener una explicación antes o después.

Estructura requerida:

1. Título.
2. Introducción.
3. Objetivo.
4. Tabla de entorno.
5. Pruebas realizadas.
6. Evidencias con imágenes.
7. Resultado de validación.
8. Limitaciones.
9. Conclusión.
```

### Uso recomendado

Este prompt sirve para documentos como validaciones de Copilot, Qodo, pruebas de integración o capturas del entorno.

---

## Prompt para documentar un repositorio

```text
Actúa como redactor técnico especializado en documentación de repositorios.

Necesito documentar el siguiente repositorio:

Nombre del repositorio:

[nombre]

Objetivo:

[objetivo]

Estructura actual:

[pegar estructura de carpetas]

Archivos importantes:

[lista de archivos]

Genera documentación Markdown que incluya:

1. Descripción general.
2. Objetivo del repositorio.
3. Estructura de carpetas.
4. Descripción de cada carpeta.
5. Archivos principales.
6. Flujo de trabajo recomendado.
7. Convenciones utilizadas.
8. Conclusión.
```

### Uso recomendado

Este prompt es útil para generar o mejorar el `README.md` principal de un repositorio.

---

## Prompt para crear un README

```text
Actúa como redactor técnico.

Necesito crear un archivo README.md para el siguiente proyecto:

Nombre del proyecto:

[nombre]

Descripción:

[descripción]

Objetivo:

[objetivo]

Tecnologías o herramientas:

[tecnologías]

Estructura del repositorio:

[estructura]

Documentación disponible:

[lista de documentos]

Genera un README en Markdown con:

1. Título del proyecto.
2. Descripción.
3. Objetivo.
4. Alcance.
5. Estructura del repositorio.
6. Documentación.
7. Uso o navegación del repositorio.
8. Autor.
9. Conclusión breve.

Mantén una redacción formal, clara y ordenada.
```

### Uso recomendado

Este prompt sirve para crear el archivo principal del repositorio de documentación.

---

## Prompt para documentar una investigación

```text
Actúa como redactor académico especializado en Tecnologías de la Información.

Necesito estructurar una investigación en formato Markdown.

Tema:

[tema]

Contenido disponible:

[pegar contenido o resumen]

Estructura requerida:

[pegar estructura]

Requisitos:
- Mantener lenguaje formal.
- Organizar con títulos y subtítulos.
- Agregar una introducción breve.
- Respetar la estructura proporcionada.
- No omitir información importante.
- No inventar datos fuera del contenido disponible.
- Agregar una conclusión breve.

Genera el documento completo en Markdown.
```

### Uso recomendado

Este prompt puede utilizarse para archivos de investigación como arquitectura de IA, optimización de prompts o uso estratégico de modelos.

---

## Prompt para documentar un workflow

```text
Actúa como redactor técnico especializado en flujos de trabajo de desarrollo.

Necesito documentar un workflow técnico.

Nombre del workflow:

[nombre]

Objetivo:

[objetivo]

Contexto:

[contexto]

Pasos del workflow:

[lista de pasos]

Herramientas utilizadas:

[herramientas]

Genera documentación Markdown con:

1. Introducción.
2. Objetivo del workflow.
3. Herramientas involucradas.
4. Flujo paso a paso.
5. Criterios de uso.
6. Buenas prácticas.
7. Riesgos o limitaciones.
8. Conclusión.
```

### Uso recomendado

Este prompt sirve para documentar el workflow de desarrollo asistido por IA.

---

## Prompt para documentar capacidades de herramientas

```text
Actúa como redactor técnico.

Necesito documentar las capacidades disponibles de las siguientes herramientas:

[herramientas]

Contexto de uso:

[contexto]

Pruebas realizadas:

[pruebas]

Genera un documento Markdown con:

1. Introducción.
2. Herramientas evaluadas.
3. Capacidades de cada herramienta.
4. Tabla comparativa.
5. Aplicación dentro del proyecto.
6. Limitaciones detectadas.
7. Conclusión.

No inventes capacidades que no hayan sido observadas o descritas.
```

### Uso recomendado

Este prompt es útil para documentar capacidades de extensiones IA como GitHub Copilot y Qodo.

---

## Prompt para documentar errores resueltos

```text
Actúa como redactor técnico.

Necesito documentar un error resuelto durante el desarrollo.

Información:

- Error encontrado: [error]
- Archivo afectado: [archivo]
- Causa identificada: [causa]
- Solución aplicada: [solución]
- Validación realizada: [validación]
- Herramientas utilizadas: [herramientas]

Genera documentación Markdown con:

1. Título del error.
2. Descripción del problema.
3. Causa.
4. Solución aplicada.
5. Validación.
6. Aprendizaje obtenido.
7. Conclusión breve.
```

### Uso recomendado

Este prompt sirve para crear bitácoras de errores, reportes de troubleshooting o documentación de debugging.

---

## Prompt para documentar decisiones técnicas

```text
Actúa como redactor técnico especializado en decisiones de arquitectura.

Necesito documentar una decisión técnica tomada en el proyecto.

Decisión:

[decisión]

Contexto:

[contexto]

Opciones consideradas:

[opciones]

Motivo de la decisión:

[motivo]

Consecuencias:

[consecuencias]

Genera documentación Markdown con:

1. Título.
2. Contexto.
3. Problema.
4. Opciones consideradas.
5. Decisión tomada.
6. Justificación.
7. Consecuencias positivas.
8. Riesgos o limitaciones.
9. Conclusión.
```

### Uso recomendado

Este prompt puede usarse para documentar elección de herramientas, arquitectura, estructura de carpetas, modelos IA o flujos de CI/CD.

---

## Prompt para revisar documentación existente

```text
Actúa como revisor técnico y editor de documentación.

Revisa el siguiente documento Markdown:

[pegar documento]

Necesito que evalúes:

1. Claridad.
2. Organización.
3. Coherencia de títulos.
4. Ortografía y gramática.
5. Precisión técnica.
6. Información faltante.
7. Secciones que podrían mejorarse.
8. Si el documento cumple su objetivo.

Entrega:
- Observaciones generales.
- Lista de mejoras.
- Versión corregida si es necesario.
```

### Uso recomendado

Este prompt sirve para mejorar archivos antes de hacer commit o entrega final.

---

## Prompt para mejorar redacción de documentación

```text
Actúa como redactor técnico académico.

Mejora la redacción del siguiente texto manteniendo su significado original:

[pegar texto]

Requisitos:
- Corregir ortografía.
- Mejorar claridad.
- Mantener lenguaje formal.
- Conservar el enfoque técnico.
- No agregar información no proporcionada.
- Entregar en formato Markdown.
```

### Uso recomendado

Este prompt es útil cuando el contenido ya existe, pero necesita mejor redacción.

---

## Prompt para generar conclusiones

```text
Actúa como redactor académico.

Necesito generar una conclusión para el siguiente documento:

[pegar resumen o contenido del documento]

La conclusión debe:
1. Sintetizar los puntos principales.
2. Relacionar el contenido con el objetivo del proyecto.
3. Mencionar beneficios y limitaciones.
4. Mantener lenguaje formal.
5. Ser breve y clara.
```

### Uso recomendado

Este prompt sirve para cerrar documentos de investigación, validación, configuración o reportes técnicos.

---

## Prompt para generar glosario técnico

```text
Actúa como redactor técnico.

Necesito generar un glosario para el siguiente proyecto:

[contexto del proyecto]

Términos a incluir:

[lista de términos]

Para cada término, proporciona:
1. Definición clara.
2. Explicación breve en contexto del proyecto.
3. Ejemplo si aplica.

Usa formato Markdown.
```

### Uso recomendado

Este prompt puede usarse para crear el archivo `recursos/glosario.md`.

---

## Conclusión

Los prompts para documentación permiten estandarizar la creación de archivos técnicos en Markdown. Al definir objetivo, contexto, estructura y restricciones, se obtienen documentos más claros, organizados y adecuados para un repositorio profesional.

Estas plantillas ayudan a mantener consistencia en la documentación del proyecto y reducen la improvisación al utilizar asistentes de inteligencia artificial.
