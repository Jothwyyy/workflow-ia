# Prompts de arquitectura

## Introducción

Este documento reúne prompts reutilizables para solicitar apoyo de asistentes de inteligencia artificial en tareas relacionadas con **arquitectura de software**. Su objetivo es ayudar a definir estructuras de carpetas, separación de responsabilidades, selección de tecnologías, organización de componentes, integración de servicios y toma de decisiones técnicas dentro del proyecto.

Estos prompts están pensados para apoyar el desarrollo de una arquitectura escalable, modular y mantenible, especialmente en proyectos web construidos con Astro, componentes reutilizables, CMS y flujos de CI/CD.

---

## Recomendaciones de uso

Antes de solicitar apoyo arquitectónico a un asistente IA, se recomienda proporcionar información clara sobre:

- Objetivo general del proyecto.
- Tecnologías utilizadas.
- Estado actual del repositorio.
- Restricciones técnicas.
- Funcionalidades esperadas.
- Tipo de contenido que manejará el proyecto.
- Necesidades de escalabilidad.
- Forma de despliegue.
- Convenciones de carpetas o commits ya definidas.

También es importante pedir que la IA justifique sus decisiones y que no proponga una arquitectura innecesariamente compleja.

---

## Prompt base para diseño de arquitectura

```text
Actúa como arquitecto de software especializado en desarrollo web moderno.

Estoy trabajando en el siguiente proyecto:

- Nombre del proyecto: [nombre]
- Objetivo general: [objetivo]
- Framework principal: [framework]
- Tecnologías relacionadas: [tecnologías]
- Tipo de proyecto: [portafolio, blog, dashboard, CMS, etc.]
- Estado actual: [describir avance]

Necesito una propuesta de arquitectura que incluya:

1. Estructura de carpetas recomendada.
2. Responsabilidad de cada carpeta.
3. Separación entre componentes, layouts, páginas, estilos y datos.
4. Recomendaciones de escalabilidad.
5. Riesgos o decisiones que debo considerar.
6. Justificación técnica de la propuesta.

No propongas una arquitectura excesivamente compleja para el tamaño del proyecto.
```

### Uso recomendado

Este prompt puede utilizarse al inicio de un proyecto o cuando se necesita reorganizar la estructura general del repositorio.

---

## Prompt para arquitectura de proyecto Astro

```text
Actúa como arquitecto frontend especializado en Astro.

Estoy desarrollando un proyecto con Astro y necesito definir una estructura escalable.

Contexto:

- Tipo de proyecto: [portafolio, blog, landing, documentación, etc.]
- Uso de componentes reutilizables: [sí/no]
- Uso de layouts: [sí/no]
- Uso de contenido dinámico o colecciones: [sí/no]
- Uso de CMS: [sí/no]
- Deployment esperado: [GitHub Pages, Vercel, Netlify, etc.]

Necesito que propongas:

1. Estructura de carpetas para `src`.
2. Organización de componentes.
3. Organización de páginas.
4. Uso recomendado de layouts.
5. Ubicación de estilos globales.
6. Organización de contenido o datos.
7. Buenas prácticas para mantener el proyecto escalable.

Incluye una explicación breve de cada carpeta propuesta.
```

### Uso recomendado

Este prompt es útil para definir la base estructural de un proyecto Astro antes de comenzar a crear componentes y páginas.

---

## Prompt para evaluar una estructura de carpetas existente

```text
Actúa como revisor de arquitectura de software.

Analiza la siguiente estructura de carpetas:

[pegar árbol del proyecto]

Contexto del proyecto:

[describir proyecto]

Necesito que evalúes:

1. Si la estructura es clara.
2. Si las responsabilidades están bien separadas.
3. Si existen carpetas innecesarias o mal ubicadas.
4. Si la estructura puede escalar.
5. Qué mejoras recomiendas.
6. Qué cambios deberían hacerse primero.

Entrega la respuesta en formato de análisis técnico con recomendaciones concretas.
```

### Uso recomendado

Este prompt se puede usar después de crear una estructura inicial para validar si está bien organizada.

---

## Prompt para separación de responsabilidades

```text
Actúa como arquitecto de software especializado en separación de responsabilidades.

Tengo el siguiente archivo o componente:

[pegar código o descripción]

Actualmente cumple varias funciones:

[describir responsabilidades actuales]

Necesito que propongas una separación más clara considerando:

1. Qué responsabilidades debería conservar el archivo principal.
2. Qué partes deberían extraerse a componentes, servicios, utilidades o archivos separados.
3. Qué nombres de archivos recomendarías.
4. Cómo se comunicarían las partes separadas.
5. Qué beneficios tendría la separación.

No modifiques el comportamiento funcional del proyecto.
```

### Uso recomendado

Este prompt ayuda cuando un archivo empieza a crecer demasiado o mezcla lógica, estructura, estilos y datos.

---

## Prompt para arquitectura de componentes reutilizables

```text
Actúa como desarrollador frontend especializado en diseño de componentes reutilizables.

Necesito diseñar un componente para:

[describir componente]

Contexto del proyecto:

- Framework: [Astro, React, etc.]
- Dónde se usará: [páginas o secciones]
- Datos que debe recibir: [props o contenido]
- Variaciones necesarias: [variantes]
- Restricciones visuales: [restricciones]

Necesito que propongas:

1. Nombre del componente.
2. Props necesarias.
3. Estructura interna recomendada.
4. Ejemplo de uso.
5. Ubicación dentro del proyecto.
6. Consideraciones de reutilización.
7. Posibles mejoras futuras.

Entrega la propuesta en formato Markdown.
```

### Uso recomendado

Este prompt sirve para planear componentes antes de crearlos, evitando duplicación o estructuras difíciles de mantener.

---

## Prompt para arquitectura de layouts

```text
Actúa como arquitecto frontend especializado en layouts.

Estoy trabajando en un proyecto web y necesito organizar los layouts.

Contexto:

- Framework: [Astro, React, etc.]
- Tipos de páginas existentes: [inicio, blog, detalle, contacto, documentación, etc.]
- Elementos comunes: [navbar, footer, SEO, metadata, scripts]
- Diferencias entre páginas: [describir diferencias]

Necesito que propongas:

1. Layouts necesarios.
2. Responsabilidad de cada layout.
3. Qué componentes deberían incluir.
4. Cómo evitar duplicación.
5. Ejemplo de estructura de archivos.
6. Recomendaciones para escalar el diseño.
```

### Uso recomendado

Este prompt es útil cuando varias páginas comparten estructura visual y se necesita organizar el código.

---

## Prompt para arquitectura de CMS

```text
Actúa como arquitecto de software especializado en integración de CMS.

Estoy desarrollando un proyecto web que necesita administración dinámica de contenido.

Contexto:

- Framework del frontend: [framework]
- Tipo de contenido: [proyectos, posts, experiencia, servicios, etc.]
- CMS considerado: [CMS]
- Forma de consumo de datos: [API, archivos Markdown, JSON, etc.]
- Deployment: [plataforma]
- Nivel de complejidad esperado: [bajo, medio, alto]

Necesito que propongas:

1. Cómo integrar el CMS al proyecto.
2. Qué datos deberían administrarse desde el CMS.
3. Qué datos deberían permanecer estáticos.
4. Cómo organizar la capa de consumo de datos.
5. Riesgos técnicos.
6. Consideraciones de escalabilidad.
7. Alternativas si el CMS resulta innecesario.

Entrega una recomendación clara y justificada.
```

### Uso recomendado

Este prompt sirve para decidir cómo integrar contenido dinámico sin sobrecomplicar el proyecto.

---

## Prompt para arquitectura de CI/CD

```text
Actúa como especialista en CI/CD y despliegue de proyectos web.

Estoy trabajando en un proyecto con las siguientes características:

- Framework: [framework]
- Repositorio: [GitHub, GitLab, etc.]
- Plataforma de despliegue: [GitHub Pages, Vercel, Netlify, etc.]
- Rama principal: [main]
- Rama de desarrollo: [develop]
- Comandos de build: [comandos]
- Comandos de prueba: [comandos si existen]

Necesito que propongas un flujo de CI/CD que incluya:

1. Ramas recomendadas.
2. Cuándo ejecutar validaciones.
3. Cuándo ejecutar build.
4. Cómo automatizar deployment.
5. Qué archivos de configuración se necesitan.
6. Riesgos comunes.
7. Cómo validar que el flujo funciona.

Entrega la respuesta paso a paso.
```

### Uso recomendado

Este prompt es útil para planear la automatización de despliegue del portafolio web.

---

## Prompt para decidir entre alternativas arquitectónicas

```text
Actúa como arquitecto de software.

Necesito elegir entre varias alternativas para una decisión técnica.

Decisión a tomar:

[describir decisión]

Opciones:

1. [opción 1]
2. [opción 2]
3. [opción 3]

Contexto del proyecto:

[contexto]

Compara las opciones considerando:

- Complejidad.
- Escalabilidad.
- Mantenibilidad.
- Costo de implementación.
- Riesgos.
- Compatibilidad con el proyecto.
- Facilidad de documentación.

Entrega una tabla comparativa y una recomendación final.
```

### Uso recomendado

Este prompt sirve para elegir entre frameworks, CMS, plataformas de despliegue, estructuras de carpetas o patrones de organización.

---

## Prompt para arquitectura mínima viable

```text
Actúa como arquitecto de software con enfoque pragmático.

Necesito definir una arquitectura mínima viable para este proyecto:

[describir proyecto]

Restricciones:

- Tiempo disponible: [tiempo]
- Experiencia del equipo: [nivel]
- Tecnologías obligatorias: [tecnologías]
- Funcionalidades principales: [funcionalidades]

Propón una arquitectura que sea:

1. Suficiente para cumplir el objetivo.
2. Fácil de implementar.
3. Fácil de documentar.
4. Escalable sin ser excesivamente compleja.
5. Compatible con futuras mejoras.

Evita sobreingeniería.
```

### Uso recomendado

Este prompt ayuda a mantener el proyecto realista y evitar arquitecturas demasiado complejas para una primera versión.

---

## Prompt para revisión de arquitectura antes de implementar

```text
Actúa como revisor técnico de arquitectura.

Antes de implementar, quiero validar la siguiente propuesta:

[pegar propuesta de arquitectura]

Contexto del proyecto:

[contexto]

Necesito que revises:

1. Si la propuesta cumple el objetivo.
2. Si hay riesgos técnicos.
3. Si hay partes innecesariamente complejas.
4. Si falta considerar algún archivo, carpeta o flujo.
5. Qué ajustes recomiendas antes de implementar.

Entrega observaciones claras y accionables.
```

### Uso recomendado

Este prompt se utiliza antes de ejecutar cambios grandes en la estructura del proyecto.

---

## Prompt para documentar una decisión arquitectónica

```text
Actúa como redactor técnico especializado en documentación de decisiones de arquitectura.

Necesito documentar la siguiente decisión técnica:

[describir decisión]

Contexto:

[contexto]

Opciones consideradas:

[opciones]

Decisión tomada:

[decisión]

Motivo:

[motivo]

Genera una documentación en formato Markdown con:

1. Título de la decisión.
2. Contexto.
3. Problema.
4. Opciones consideradas.
5. Decisión final.
6. Justificación.
7. Consecuencias positivas.
8. Riesgos o limitaciones.
```

### Uso recomendado

Este prompt sirve para registrar decisiones importantes del proyecto, como elección de Astro, estructura de carpetas, CMS o flujo de CI/CD.

---

## Prompt para generar diagrama textual de arquitectura

```text
Actúa como arquitecto de software.

Con base en la siguiente descripción del proyecto:

[descripción]

Genera un diagrama textual de arquitectura usando formato de árbol o bloques ASCII.

Debe mostrar:

1. Capas principales del sistema.
2. Relación entre frontend, CMS, repositorio y deployment.
3. Flujo general de datos.
4. Responsabilidad de cada parte.

No generes imagen. Usa texto en formato Markdown.
```

### Uso recomendado

Este prompt es útil para crear diagramas simples que puedan incluirse en documentación Markdown.

---

## Conclusión

Los prompts de arquitectura permiten planificar mejor la estructura técnica del proyecto antes de implementar cambios. Al solicitar propuestas justificadas, comparaciones y revisiones, se reduce el riesgo de crear una arquitectura desordenada, difícil de mantener o innecesariamente compleja.

Estas plantillas deben utilizarse como apoyo para la toma de decisiones, pero la arquitectura final debe ajustarse al alcance real del proyecto, las herramientas disponibles y los criterios del desarrollador.
