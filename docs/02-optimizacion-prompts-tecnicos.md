# Optimización de prompts técnicos

## Introducción

La optimización de prompts técnicos consiste en diseñar instrucciones claras, estructuradas y específicas para obtener mejores resultados de los asistentes de inteligencia artificial en tareas relacionadas con programación, desarrollo web, documentación técnica y análisis de sistemas.

En el ámbito de las Tecnologías de la Información, la ingeniería de prompts puede entenderse como un puente entre la comunicación humana y las capacidades computacionales del modelo. Un prompt bien estructurado permite guiar al asistente hacia respuestas más precisas, reducir ambigüedades y mejorar la calidad de los resultados obtenidos en tareas técnicas.

## 2.1 Estructura de prompts técnicos

Un prompt técnico efectivo debe contener instrucciones claras y organizadas. Para lograr resultados consistentes, pueden utilizarse frameworks como **CO-STAR**, que organiza la solicitud en seis elementos:

- **Contexto**: Información necesaria para comprender la situación.
- **Objetivo**: Resultado esperado.
- **Estilo**: Forma en que debe redactarse la respuesta.
- **Tono**: Nivel de formalidad o enfoque comunicativo.
- **Audiencia**: Persona o grupo al que va dirigida la respuesta.
- **Formato**: Estructura esperada de la salida.

También es recomendable colocar las instrucciones principales al inicio del prompt para establecer una dirección clara antes de procesar datos adicionales. Esta práctica ayuda a que el modelo identifique desde el principio cuál es la tarea principal y qué tipo de respuesta se espera.

Asimismo, el uso de delimitadores, como triple comillas `"""`, etiquetas XML o separadores `###`, permite distinguir instrucciones, código y contenido de referencia. Esto reduce la ambigüedad interpretativa del modelo y facilita que el asistente diferencie entre lo que debe analizar y lo que debe ejecutar como instrucción.

## 2.2 Cómo proporcionar contexto técnico

Un prompt es más efectivo cuando incluye antecedentes suficientes sobre el entorno donde se aplicará la solución. En tareas de desarrollo web, programación o administración de sistemas, es importante especificar elementos como:

- Lenguaje de programación utilizado.
- Framework o librería.
- Versión del entorno.
- Sistema operativo.
- Fragmento de código relevante.
- Error recibido.
- Comportamiento esperado.
- Restricciones del proyecto.
- Aplicaciones involucradas.
- Marco temporal o versión de la documentación consultada.

Proporcionar este contexto evita que el modelo dependa únicamente de su conocimiento preentrenado y reduce la posibilidad de obtener respuestas imprecisas o alucinaciones técnicas.

En desarrollo web, por ejemplo, no es suficiente pedir “corrige mi componente”. Es más útil indicar si el proyecto utiliza Astro, React, Tailwind CSS, Vite, Node.js u otra tecnología específica. También es recomendable proporcionar el archivo relacionado, el error exacto y el resultado esperado.

Si el modelo no cuenta con la información necesaria, se le debe instruir explícitamente para que indique que no la conoce o que necesita más contexto. Esta práctica ayuda a reducir respuestas inventadas, especialmente cuando se trabaja con documentación actualizada, bases de datos internas o configuraciones específicas del proyecto.

## 2.3 División de problemas complejos

Las tareas complejas de programación no deben solicitarse en una sola interacción demasiado amplia. Es preferible dividir el problema en pasos manejables mediante el **encadenamiento de prompts**, donde cada respuesta sirve como entrada para la siguiente solicitud.

Por ejemplo, en lugar de pedir:

> “Crea todo el sistema completo con frontend, backend, base de datos y documentación.”

Es mejor dividirlo en etapas:

1. Definir los requisitos del sistema.
2. Diseñar la arquitectura.
3. Crear el esquema de base de datos.
4. Generar los endpoints del backend.
5. Crear los componentes del frontend.
6. Documentar el funcionamiento.
7. Proponer pruebas.

Este enfoque permite detectar errores de forma temprana y mantener mayor control sobre el resultado.

Otra técnica relacionada es la **Cadena de Pensamiento** o **Chain-of-Thought**, que consiste en solicitar al modelo que razone paso a paso antes de entregar una respuesta final. En tareas técnicas, esto puede ayudar a identificar fallos lógicos en etapas intermedias y mejorar la precisión en la resolución de problemas algorítmicos.

Sin embargo, en documentación o desarrollo profesional, es recomendable pedir una explicación clara del proceso de solución sin depender ciegamente del razonamiento generado por el modelo. La respuesta debe revisarse y validarse antes de aplicarse al proyecto.

## 2.4 Prompts para debugging

Para tareas de **debugging**, el prompt debe incluir el mensaje de error exacto, el fragmento de código relevante y una descripción clara del comportamiento esperado.

Un prompt útil para debugging puede tener esta estructura:

```text
Estoy trabajando con [lenguaje/framework].

Este es el código que presenta el problema:

[pegar código]

Este es el error exacto:

[pegar error]

El comportamiento esperado es:

[describir resultado esperado]

Analiza la causa probable del error y propón una solución explicada paso a paso.
```

Este tipo de prompt permite que el asistente identifique la causa raíz del problema y proponga soluciones más precisas.

También se puede solicitar al modelo que proponga múltiples soluciones ordenadas por probabilidad de éxito. Esto resulta útil cuando un error puede tener varias causas posibles, como dependencias mal instaladas, rutas incorrectas, conflictos de versiones o errores de configuración.

En un entorno de desarrollo con Astro, por ejemplo, un prompt de debugging debe indicar el archivo afectado, el componente relacionado, el comando ejecutado y el mensaje exacto mostrado en la terminal o navegador.

## 2.5 Prompts para refactorización

La **refactorización** consiste en mejorar la estructura interna del código sin modificar su comportamiento esperado. Para solicitar una refactorización a un asistente de IA, es importante indicar qué aspecto se desea mejorar.

Algunos criterios pueden ser:

- Legibilidad.
- Rendimiento.
- Seguridad.
- Modularidad.
- Eliminación de código repetido.
- Separación de responsabilidades.
- Cumplimiento de buenas prácticas.
- Mantenimiento de la lógica funcional original.

Un ejemplo de prompt para refactorización sería:

```text
Refactoriza el siguiente código manteniendo su comportamiento original.

Prioriza:
- legibilidad;
- modularidad;
- seguridad;
- buenas prácticas;
- separación de responsabilidades.

Explica los cambios realizados y evita modificar la lógica funcional si no es necesario.

[código]
```

En este tipo de tareas, es importante especificar que el asistente no debe cambiar el comportamiento del programa a menos que se indique lo contrario. Esto evita que el modelo genere una solución aparentemente mejor organizada, pero incompatible con los requisitos originales.

## 2.6 Prompts para generación modular

La generación modular permite solicitar al asistente que produzca soluciones divididas en partes independientes. Esto es útil en proyectos de software donde se requiere organizar el código por componentes, rutas, servicios, controladores o módulos.

Una técnica relacionada es **Skeleton-of-Thought** o **SoT**, donde primero se define una estructura general o “esqueleto” del proyecto y después se solicita completar cada parte de forma ordenada.

Ejemplo:

```text
Primero genera la estructura general de carpetas y archivos para este proyecto.

Después, desarrolla cada módulo por separado.

No generes todo el código en una sola respuesta.
```

Este enfoque ayuda a mantener el orden del proyecto y reduce la posibilidad de respuestas extensas, incompletas o difíciles de revisar.

En el caso de un portafolio web con Astro, la generación modular puede aplicarse para separar componentes reutilizables, layouts, páginas, contenido dinámico, estilos, configuración del CMS y flujos de despliegue. De esta forma, el asistente no produce una solución monolítica, sino una propuesta dividida en partes comprensibles y verificables.

## 2.7 Reutilización de prompts

La reutilización de prompts consiste en crear plantillas que puedan adaptarse a distintas tareas técnicas. Estas plantillas pueden incluir variables como lenguaje, framework, tipo de error, formato de salida o nivel de explicación.

Ejemplo de plantilla reutilizable:

```text
Actúa como un desarrollador especializado en [tecnología].

Analiza el siguiente problema:

[descripción]

Contexto del proyecto:

[contexto]

Código relevante:

[código]

Resultado esperado:

[resultado]

Entrega la respuesta en formato:

[formato]
```

El uso de plantillas permite ahorrar tiempo, mantener consistencia y mejorar la calidad de las respuestas en tareas recurrentes como documentación de APIs, pruebas unitarias, análisis de errores o generación de componentes.

También pueden utilizarse **macros de prompts**, es decir, instrucciones estructuradas y reutilizables que encapsulan roles, restricciones y variables que cambian según el proyecto. Estas macros permiten estandarizar la forma en que se solicita ayuda a la IA y aseguran que se mantengan requisitos de formato, alcance y validación.

La estandarización de prompts es especialmente útil cuando se trabaja en proyectos largos, ya que evita formular solicitudes improvisadas y facilita mantener un flujo de trabajo más ordenado.

## Conclusión

La optimización de prompts técnicos permite utilizar asistentes de inteligencia artificial de manera más precisa y controlada dentro de proyectos de desarrollo. Una instrucción clara, con contexto suficiente, formato definido y restricciones específicas, reduce errores y mejora la calidad de las respuestas generadas.

En tareas como debugging, refactorización, generación modular y documentación técnica, los prompts deben formularse de manera estructurada para que el asistente comprenda el problema y proponga soluciones útiles. Además, la reutilización de plantillas ayuda a mantener consistencia en el flujo de trabajo y evita el uso improvisado de la IA como simple generador automático de código.
