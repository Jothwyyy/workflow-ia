# Prompts de debugging

## Introducción

Este documento reúne prompts reutilizables para apoyar tareas de **debugging** o depuración de errores con asistentes de inteligencia artificial. Su propósito es establecer plantillas claras para analizar fallos, interpretar mensajes de error, revisar fragmentos de código y proponer soluciones verificables.

Estos prompts están pensados para utilizarse en proyectos de desarrollo web, especialmente en entornos con Astro, JavaScript, TypeScript, Node.js, Git, VS Code y flujos de trabajo asistidos por IA.

---

## Recomendaciones de uso

Antes de solicitar ayuda a un asistente IA para depurar un error, se recomienda recopilar la siguiente información:

- Lenguaje o framework utilizado.
- Archivo donde ocurre el problema.
- Mensaje de error exacto.
- Comando ejecutado.
- Comportamiento esperado.
- Comportamiento obtenido.
- Fragmento de código relacionado.
- Cambios recientes realizados.
- Sistema operativo o entorno de ejecución.

Mientras más claro sea el contexto, mayor será la probabilidad de obtener una respuesta útil y precisa.

---

## Prompt base para debugging general

```text
Actúa como un desarrollador especializado en debugging.

Estoy trabajando en un proyecto con las siguientes características:

- Lenguaje: [lenguaje]
- Framework: [framework]
- Entorno: [sistema operativo o entorno]
- Editor: [editor]
- Archivo relacionado: [ruta del archivo]

Tengo el siguiente problema:

[descripción del problema]

Mensaje de error exacto:

[pegar mensaje de error]

Código relacionado:

[pegar código]

Comportamiento esperado:

[describir qué debería ocurrir]

Comportamiento actual:

[describir qué ocurre realmente]

Necesito que:
1. Identifiques la causa probable del error.
2. Expliques el problema de forma clara.
3. Propongas una solución mínima.
4. Indiques cómo verificar que el error fue corregido.
5. Señales posibles riesgos o causas alternativas.
```

### Uso recomendado

Este prompt se puede usar como plantilla principal cuando aparece un error en cualquier parte del proyecto.

---

## Prompt para errores en consola del navegador

```text
Actúa como desarrollador frontend especializado en análisis de errores del navegador.

Estoy trabajando en un proyecto web y aparece el siguiente error en la consola del navegador:

[pegar error de consola]

Contexto del proyecto:

- Framework: [framework]
- Archivo relacionado: [archivo]
- Acción que provoca el error: [acción]
- Navegador utilizado: [navegador]

Código relacionado:

[pegar código]

Necesito que:
1. Expliques qué significa el error.
2. Identifiques la causa más probable.
3. Indiques qué parte del código revisar.
4. Propongas una solución.
5. Sugieras cómo comprobar la corrección en el navegador.
```

### Uso recomendado

Este prompt es útil para errores de JavaScript, problemas de renderizado, eventos, manipulación del DOM o fallos visibles en la consola del navegador.

---

## Prompt para errores en terminal

```text
Actúa como desarrollador especializado en entornos de desarrollo y terminal.

Ejecuté el siguiente comando:

[pegar comando]

Y obtuve este error:

[pegar salida completa de la terminal]

Contexto:

- Sistema operativo: [sistema operativo]
- Entorno: [WSL, Windows, Linux, macOS, etc.]
- Versión de Node: [versión]
- Gestor de paquetes: [npm, pnpm, yarn]
- Proyecto o framework: [framework]
- Ruta donde ejecuté el comando: [ruta]

Necesito que:
1. Expliques el significado del error.
2. Identifiques la causa probable.
3. Propongas pasos de solución ordenados.
4. Indiques qué comandos debo ejecutar.
5. Señales qué debo evitar para no empeorar el problema.
```

### Uso recomendado

Este prompt sirve para errores al instalar dependencias, ejecutar servidores de desarrollo, compilar proyectos, usar Git o trabajar desde WSL.

---

## Prompt para debugging en Astro

```text
Actúa como desarrollador frontend especializado en Astro.

Estoy trabajando en un proyecto Astro y tengo el siguiente problema:

[descripción del problema]

Archivo relacionado:

[ruta del archivo]

Mensaje de error:

[pegar error]

Código relacionado:

[pegar código]

Contexto adicional:

- Versión de Astro: [versión]
- Uso componentes: [sí/no]
- Uso layouts: [sí/no]
- Uso colecciones de contenido: [sí/no]
- Comando ejecutado: [comando]

Necesito que:
1. Identifiques la causa más probable.
2. Expliques el error considerando cómo funciona Astro.
3. Propongas una solución mínima.
4. Indiques si el problema está relacionado con imports, rutas, props, layouts, componentes o configuración.
5. Muestres cómo verificar la solución.
```

### Uso recomendado

Este prompt está diseñado para errores relacionados con componentes `.astro`, layouts, imports, rutas dinámicas, content collections o configuración de Astro.

---

## Prompt para errores de imports o rutas

```text
Actúa como desarrollador especializado en resolución de errores de imports y rutas de archivos.

Tengo un problema al importar un archivo o componente.

Error:

[pegar error]

Archivo donde ocurre el error:

[ruta del archivo]

Import utilizado:

[pegar línea de importación]

Estructura relevante del proyecto:

[pegar estructura de carpetas relacionada]

Necesito que:
1. Verifiques si la ruta del import es correcta.
2. Expliques por qué puede estar fallando.
3. Propongas la ruta correcta.
4. Indiques si el problema puede estar relacionado con mayúsculas, minúsculas, extensión del archivo o ubicación.
5. Sugieras cómo comprobar que el import funciona.
```

### Uso recomendado

Este prompt es útil cuando aparecen errores como archivos no encontrados, imports incorrectos, rutas relativas mal construidas o diferencias entre Windows y Linux/WSL.

---

## Prompt para errores con dependencias

```text
Actúa como desarrollador especializado en gestión de dependencias.

Tengo un problema relacionado con dependencias en mi proyecto.

Comando ejecutado:

[pegar comando]

Error obtenido:

[pegar error]

Archivo package.json:

[pegar contenido relevante]

Contexto:

- Gestor de paquetes: [npm, pnpm, yarn]
- Versión de Node: [versión]
- Framework: [framework]
- Sistema operativo: [sistema]

Necesito que:
1. Identifiques si el problema está relacionado con instalación, versiones o incompatibilidades.
2. Propongas una solución paso a paso.
3. Indiques si debo borrar node_modules, package-lock.json u otro archivo.
4. Sugieras el comando correcto para reinstalar o corregir dependencias.
5. Expliques cómo verificar que el problema fue resuelto.
```

### Uso recomendado

Este prompt se puede usar cuando fallan instalaciones, compilaciones, dependencias incompatibles o scripts definidos en `package.json`.

---

## Prompt para debugging con Git

```text
Actúa como especialista en Git y control de versiones.

Estoy trabajando en un repositorio y tengo el siguiente problema con Git:

[describir problema]

Comando ejecutado:

[pegar comando]

Salida de la terminal:

[pegar salida]

Contexto:

- Rama actual: [rama]
- Acción que intentaba realizar: [commit, merge, push, pull, rebase, etc.]
- Si ya hice push: [sí/no]
- Si trabajo solo o en equipo: [solo/equipo]

Necesito que:
1. Expliques qué está ocurriendo.
2. Me indiques el comando más seguro para resolverlo.
3. Señales si existe riesgo de perder cambios.
4. Propongas una solución paso a paso.
5. Indiques cómo verificar que el repositorio quedó correcto.
```

### Uso recomendado

Este prompt sirve para problemas con commits, ramas, merges, push, pull, conflictos, mensajes de commit o historial.

---

## Prompt para detectar causa raíz

```text
Actúa como ingeniero de software especializado en análisis de causa raíz.

Tengo el siguiente error o comportamiento inesperado:

[describir problema]

Información disponible:

- Error exacto: [error]
- Código relacionado: [código]
- Cambios recientes: [cambios]
- Comportamiento esperado: [esperado]
- Comportamiento actual: [actual]
- Archivos involucrados: [archivos]

Necesito que realices un análisis de causa raíz.

Organiza la respuesta en:
1. Causa más probable.
2. Evidencia que apunta a esa causa.
3. Causas alternativas.
4. Pruebas para confirmar o descartar cada causa.
5. Solución recomendada.
```

### Uso recomendado

Este prompt es útil cuando no se conoce claramente el origen del error o cuando existen varias causas posibles.

---

## Prompt para validar una solución de debugging

```text
Actúa como revisor técnico.

La IA me propuso la siguiente solución para corregir un error:

[pegar solución]

Contexto del error:

[pegar contexto]

Código original:

[pegar código original]

Necesito que revises:
1. Si la solución es técnicamente correcta.
2. Si puede causar efectos secundarios.
3. Si existe una solución más simple.
4. Si respeta la estructura del proyecto.
5. Qué pruebas debo realizar antes de aceptar el cambio.
```

### Uso recomendado

Este prompt ayuda a verificar soluciones propuestas por IA antes de aplicarlas al proyecto.

---

## Prompt para documentar un error resuelto

```text
Actúa como redactor técnico.

Necesito documentar un error que fue resuelto durante el desarrollo.

Información:

- Error encontrado: [error]
- Archivo afectado: [archivo]
- Causa del problema: [causa]
- Solución aplicada: [solución]
- Cómo se verificó: [verificación]
- Fecha o etapa del proyecto: [fecha o etapa]

Genera una documentación breve en formato Markdown con:
1. Descripción del error.
2. Causa identificada.
3. Solución aplicada.
4. Validación realizada.
5. Aprendizaje obtenido.
```

### Uso recomendado

Este prompt sirve para dejar evidencia de errores corregidos y fortalecer la documentación del proyecto.

---

## Prompt para debugging paso a paso

```text
Actúa como mentor de programación.

Tengo un error y quiero resolverlo paso a paso, sin que me des directamente una solución extensa.

Error:

[pegar error]

Código relacionado:

[pegar código]

Guíame de esta forma:
1. Primero explícame qué significa el error.
2. Después dime qué debo revisar.
3. Luego espera a que te confirme el resultado.
4. No avances al siguiente paso hasta que valide el anterior.
```

### Uso recomendado

Este prompt es útil cuando se quiere aprender el proceso de depuración en lugar de solo obtener una solución final.

---

## Conclusión

Los prompts de debugging permiten estructurar mejor la comunicación con asistentes de IA al momento de resolver errores. Al incluir contexto técnico, mensajes exactos, archivos involucrados y comportamiento esperado, se reduce la probabilidad de obtener respuestas genéricas o incorrectas.

Estas plantillas deben utilizarse como apoyo, pero toda solución propuesta debe ser revisada, probada y validada antes de integrarse al proyecto.
