# Prompts para troubleshooting

## Introducción

Este documento reúne prompts reutilizables para apoyar tareas de **troubleshooting**, es decir, diagnóstico y resolución de problemas técnicos relacionados con el entorno de desarrollo, instalación de herramientas, dependencias, configuración de proyectos, control de versiones, WSL, Visual Studio Code, despliegue y flujos de CI/CD.

A diferencia del debugging, que se enfoca principalmente en errores dentro del código, el troubleshooting abarca problemas más amplios del entorno, configuración, herramientas, comandos, permisos, rutas, integración entre servicios y comportamiento inesperado del proyecto.

---

## Recomendaciones de uso

Antes de solicitar ayuda a un asistente IA para troubleshooting, se recomienda recopilar la mayor cantidad posible de información técnica:

- Sistema operativo.
- Entorno utilizado, por ejemplo Windows, WSL, Linux o macOS.
- Editor de código.
- Framework o herramienta afectada.
- Comando ejecutado.
- Mensaje de error completo.
- Ruta donde ocurrió el problema.
- Cambios recientes.
- Archivos de configuración relacionados.
- Resultado esperado.
- Resultado obtenido.

También es recomendable pedir una solución paso a paso y evitar ejecutar comandos destructivos sin entender sus consecuencias.

---

## Prompt base para troubleshooting general

```text
Actúa como especialista en troubleshooting de entornos de desarrollo.

Tengo el siguiente problema técnico:

[describir problema]

Contexto:

- Sistema operativo: [sistema operativo]
- Entorno: [Windows, WSL, Linux, macOS, etc.]
- Editor: [editor]
- Proyecto o framework: [framework]
- Herramienta afectada: [herramienta]
- Ruta donde ocurre el problema: [ruta]

Comando ejecutado:

[pegar comando]

Mensaje de error o comportamiento observado:

[pegar error o descripción]

Resultado esperado:

[describir qué debería ocurrir]

Necesito que:
1. Identifiques las causas más probables.
2. Propongas soluciones ordenadas de menor a mayor riesgo.
3. Indiques qué comandos ejecutar.
4. Expliques qué hace cada comando.
5. Señales qué debo evitar para no perder información.
6. Indiques cómo verificar que el problema fue resuelto.
```

### Uso recomendado

Este prompt sirve como plantilla principal para problemas de entorno, herramientas o configuración.

---

## Prompt para problemas en Visual Studio Code

```text
Actúa como especialista en Visual Studio Code y entornos de desarrollo.

Tengo un problema en Visual Studio Code:

[describir problema]

Contexto:

- Sistema operativo: [sistema]
- Entorno abierto: [Windows, WSL, contenedor, remoto, etc.]
- Extensiones involucradas: [extensiones]
- Proyecto abierto: [proyecto]
- Archivo o carpeta afectada: [ruta]

Comportamiento observado:

[describir qué ocurre]

Comportamiento esperado:

[describir qué debería ocurrir]

Necesito que:
1. Identifiques posibles causas.
2. Indiques qué configuraciones revisar.
3. Sugieras pasos para solucionarlo.
4. Indiques si el problema puede estar relacionado con extensiones.
5. Propongas una forma de validar la solución.
```

### Uso recomendado

Este prompt se usa para problemas con extensiones, terminal integrada, rutas, vista previa de Markdown, WSL en VS Code o comportamiento inesperado del editor.

---

## Prompt para problemas con WSL

```text
Actúa como especialista en WSL y entornos Linux sobre Windows.

Tengo el siguiente problema en WSL:

[describir problema]

Contexto:

- Distribución Linux: [Ubuntu u otra]
- Ruta actual: [ruta]
- Proyecto: [proyecto]
- Comando ejecutado: [comando]
- Archivo o carpeta involucrada: [archivo/carpeta]

Salida de la terminal:

[pegar salida]

Necesito que:
1. Explique la causa probable.
2. Indique si el problema está relacionado con rutas, permisos, archivos, Windows o Linux.
3. Proponga comandos seguros para resolverlo.
4. Explique cada comando.
5. Indique cómo verificar la solución.
```

### Uso recomendado

Este prompt es útil para problemas con rutas `/mnt/c`, permisos, archivos en Windows desde WSL, terminal, comandos Linux o integración con VS Code.

---

## Prompt para problemas de rutas y archivos

```text
Actúa como especialista en sistemas de archivos y rutas de proyectos.

Tengo un problema relacionado con rutas o archivos.

Estructura del proyecto:

[pegar árbol de carpetas]

Archivo donde ocurre el problema:

[ruta del archivo]

Ruta que estoy usando:

[ruta actual]

Problema observado:

[describir problema]

Necesito que:
1. Verifiques si la ruta es correcta.
2. Expliques si debo usar ruta relativa o absoluta.
3. Indiques la ruta correcta.
4. Señales posibles errores por mayúsculas, minúsculas o nombres de carpetas.
5. Explique cómo comprobar que el archivo existe desde terminal.
```

### Uso recomendado

Este prompt funciona para problemas con imágenes en Markdown, imports, archivos no encontrados, rutas en WSL o referencias incorrectas.

---

## Prompt para problemas con imágenes en Markdown

```text
Actúa como especialista en documentación Markdown.

Tengo un problema: las imágenes no se muestran en mi archivo Markdown.

Contexto:

- Archivo Markdown: [ruta del archivo .md]
- Carpeta de imágenes: [ruta de la carpeta]
- Imagen usada: [nombre exacto]
- Ruta escrita en Markdown: [ruta usada]

Estructura relevante:

[pegar estructura de carpetas]

Necesito que:
1. Verifiques si la ruta relativa es correcta.
2. Indiques cómo debería escribirse la imagen en Markdown.
3. Expliques si el problema está en la ubicación del archivo, el nombre, la extensión o la vista previa.
4. Indiques cómo comprobarlo en VS Code.
5. Propongas la corrección exacta.
```

### Uso recomendado

Este prompt sirve para solucionar problemas al insertar evidencias, capturas o imágenes dentro de archivos `.md`.

---

## Prompt para problemas con dependencias de Node

```text
Actúa como especialista en Node.js y gestión de dependencias.

Tengo un problema con dependencias en mi proyecto.

Contexto:

- Versión de Node: [versión]
- Gestor de paquetes: [npm, pnpm, yarn]
- Framework: [framework]
- Sistema operativo o entorno: [sistema]
- Archivo package.json: [pegar contenido relevante]

Comando ejecutado:

[comando]

Error obtenido:

[pegar error completo]

Necesito que:
1. Identifiques la causa probable.
2. Indiques si el problema está relacionado con versiones, instalación o incompatibilidades.
3. Propongas pasos de solución.
4. Indiques si conviene borrar `node_modules` o archivos lock.
5. Proporciones comandos seguros.
6. Explique cómo verificar que el proyecto funciona.
```

### Uso recomendado

Este prompt se usa para problemas con instalación, paquetes rotos, errores en `npm install`, `npm run dev` o incompatibilidades.

---

## Prompt para problemas con Git

```text
Actúa como especialista en Git.

Tengo un problema con mi repositorio.

Contexto:

- Rama actual: [rama]
- Acción realizada: [commit, push, pull, merge, rebase, amend, etc.]
- ¿Ya hice push?: [sí/no]
- ¿Trabajo solo o en equipo?: [solo/equipo]

Comando ejecutado:

[comando]

Salida de Git:

[pegar salida]

Necesito que:
1. Expliques qué está ocurriendo.
2. Indiques el comando más seguro para resolverlo.
3. Señales si hay riesgo de perder cambios.
4. Propongas una solución paso a paso.
5. Indiques cómo verificar el estado final con `git status` o `git log`.
```

### Uso recomendado

Este prompt sirve para problemas de commits, mensajes incorrectos, ramas, merges, conflictos, pushes o historial.

---

## Prompt para problemas con commits

```text
Actúa como asistente especializado en Conventional Commits y Git.

Tengo un problema o duda sobre un commit.

Cambios realizados:

[describir cambios]

Mensaje de commit actual:

[mensaje actual]

Situación:

- ¿El commit ya fue creado?: [sí/no]
- ¿El commit ya fue enviado con push?: [sí/no]
- Rama actual: [rama]
- Trabajo individual o equipo: [individual/equipo]

Necesito que:
1. Indiques si el tipo de commit es correcto.
2. Sugieras un mejor mensaje si aplica.
3. Indiques si conviene usar `git commit --amend`.
4. Explique qué hacer si ya hice push.
5. Propongas el comando correcto.
```

### Uso recomendado

Este prompt ayuda a corregir mensajes de commit, elegir entre `docs`, `chore`, `feat`, `fix`, `test`, etc.

---

## Prompt para problemas con Astro

```text
Actúa como especialista en Astro.

Tengo un problema en un proyecto Astro.

Contexto:

- Versión de Astro: [versión]
- Archivo afectado: [ruta]
- Tipo de archivo: [.astro, .ts, .js, .md, etc.]
- Comando ejecutado: [comando]
- Entorno: [Windows, WSL, Linux, etc.]

Error o comportamiento observado:

[pegar error]

Código relacionado:

[pegar código]

Necesito que:
1. Identifiques la causa más probable.
2. Indiques si el problema está relacionado con componentes, layouts, rutas, props, imports, content collections o configuración.
3. Propongas una solución mínima.
4. Indiques cómo verificar la solución.
5. Señales posibles causas alternativas.
```

### Uso recomendado

Este prompt se usa para problemas de configuración, componentes, content collections, imports, rutas o despliegue en Astro.

---

## Prompt para problemas con despliegue

```text
Actúa como especialista en despliegue de proyectos web.

Tengo un problema al desplegar mi proyecto.

Contexto:

- Framework: [framework]
- Plataforma de despliegue: [GitHub Pages, Vercel, Netlify, etc.]
- Repositorio: [GitHub, GitLab, etc.]
- Rama utilizada: [rama]
- Comando de build: [comando]
- Archivo de configuración relevante: [archivo]

Error obtenido:

[pegar error]

Necesito que:
1. Identifiques la causa probable.
2. Revises si el problema puede estar en rutas, configuración base, build, permisos o rama.
3. Propongas una solución paso a paso.
4. Indiques qué archivos revisar.
5. Explique cómo validar que el despliegue funciona.
```

### Uso recomendado

Este prompt sirve para errores en GitHub Pages, Vercel, Netlify o configuración de build.

---

## Prompt para problemas de CI/CD

```text
Actúa como especialista en CI/CD.

Tengo un problema en un flujo de integración continua o despliegue continuo.

Contexto:

- Plataforma: [GitHub Actions, GitLab CI, etc.]
- Framework: [framework]
- Archivo del workflow: [ruta]
- Rama que dispara el flujo: [rama]
- Acción esperada: [build, test, deploy, etc.]

Archivo de configuración:

[pegar YAML o contenido relevante]

Error del workflow:

[pegar error]

Necesito que:
1. Expliques el error.
2. Identifiques si el problema está en sintaxis, permisos, comandos, secrets, ramas o dependencias.
3. Propongas correcciones.
4. Indiques cómo probar el workflow.
5. Señales riesgos o recomendaciones.
```

### Uso recomendado

Este prompt se utiliza para problemas con workflows automatizados, GitHub Actions, builds o deployments.

---

## Prompt para problemas con extensiones IA

```text
Actúa como especialista en configuración de extensiones IA en Visual Studio Code.

Tengo un problema con una extensión IA.

Extensión:

[nombre de la extensión]

Contexto:

- Editor: Visual Studio Code
- Entorno: [Windows, WSL, remoto, etc.]
- Cuenta o sesión iniciada: [sí/no]
- Repositorio abierto: [sí/no]
- Función que intento usar: [chat, autocompletado, análisis, etc.]

Problema observado:

[describir problema]

Necesito que:
1. Identifiques posibles causas.
2. Indiques qué configuraciones revisar.
3. Explique si el problema puede estar relacionado con autenticación, permisos, cuenta o conexión.
4. Propongas pasos para validar funcionamiento.
5. Indiques cómo documentar la prueba.
```

### Uso recomendado

Este prompt sirve para problemas con Copilot, Qodo u otras extensiones IA dentro de VS Code.

---

## Prompt para ordenar diagnóstico por prioridad

```text
Actúa como analista técnico.

Tengo el siguiente problema:

[describir problema]

Información disponible:

[pegar contexto, errores y comandos]

Necesito que organices el diagnóstico por prioridad:

1. Causas más probables.
2. Causas menos probables.
3. Soluciones rápidas y seguras.
4. Soluciones que requieren más cuidado.
5. Comandos de verificación.
6. Recomendación final.

No propongas comandos destructivos sin advertencia.
```

### Uso recomendado

Este prompt ayuda a no saltar directamente a soluciones riesgosas y resolver el problema de forma ordenada.

---

## Prompt para crear bitácora de troubleshooting

```text
Actúa como redactor técnico.

Necesito documentar un problema técnico resuelto.

Información:

- Problema: [problema]
- Entorno: [entorno]
- Herramienta afectada: [herramienta]
- Causa identificada: [causa]
- Solución aplicada: [solución]
- Comandos utilizados: [comandos]
- Validación realizada: [validación]

Genera una bitácora en formato Markdown con:

1. Título del problema.
2. Contexto.
3. Descripción del error.
4. Diagnóstico.
5. Solución aplicada.
6. Verificación.
7. Aprendizaje obtenido.
8. Conclusión breve.
```

### Uso recomendado

Este prompt sirve para dejar registro de problemas resueltos dentro de documentación técnica.

---

## Conclusión

Los prompts de troubleshooting permiten resolver problemas técnicos de manera más ordenada y segura. Al proporcionar contexto del entorno, comandos ejecutados, errores completos y resultados esperados, el asistente IA puede identificar causas probables y proponer soluciones más precisas.

Estas plantillas deben utilizarse como apoyo, pero antes de ejecutar comandos que modifiquen archivos, dependencias, historial de Git o configuración del sistema, es necesario revisar cuidadosamente sus efectos.
