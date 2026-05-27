# Documentación

## Propósito

La carpeta `docs/` contiene la capa documental principal del repositorio. Su propósito es definir el marco teórico, técnico y metodológico que sustenta el workflow de trabajo asistido por IA documentado en este proyecto.

Aquí no se almacenan prompts reutilizables ni evidencias de pruebas, sino documentos de referencia que explican cómo pensar, organizar y evaluar el uso de asistentes IA dentro de tareas técnicas.

## Contenido disponible

- `01-arquitectura-asistentes-ia.md`: fundamentos sobre contexto, memoria, tipos de modelos y limitaciones de asistentes IA.
- `02-optimizacion-prompts-tecnicos.md`: principios para redactar prompts técnicos con mejor contexto, estructura y precisión.
- `03-uso-estrategico-modelos.md`: criterios para decidir cuándo usar modelos rápidos, avanzados o iniciar nuevas conversaciones.
- `04-capacidades-extensiones-ia.md`: registro de capacidades observadas en GitHub Copilot y Qodo dentro de VS Code.

## Estructura funcional

Los archivos siguen una secuencia lógica de lectura:

1. `01-arquitectura-asistentes-ia.md` establece los fundamentos del comportamiento de los modelos y sus límites operativos.
2. `02-optimizacion-prompts-tecnicos.md` convierte esos fundamentos en criterios aplicables a la redacción de instrucciones.
3. `03-uso-estrategico-modelos.md` baja la discusión a decisiones de uso dentro de sesiones reales de trabajo.
4. `04-capacidades-extensiones-ia.md` documenta herramientas concretas integradas en el entorno de desarrollo.

Esta secuencia conecta teoría, formulación de instrucciones, estrategia operativa y validación de herramientas.

## Rol dentro del repositorio

Usa `docs/` cuando necesites:

- comprender la base conceptual del workflow;
- justificar decisiones relacionadas con uso de IA;
- consultar documentación narrativa antes de redactar nuevas secciones;
- mantener coherencia técnica entre los documentos del repositorio.

En relación con el resto del repositorio, `docs/` actúa como capa de referencia. `biblioteca/` reutiliza y operacionaliza muchos de estos criterios en forma de prompts, mientras que `pruebas/` aporta evidencia empírica de capacidades descritas o utilizadas en los documentos.

## Convención documental

Los archivos de esta carpeta siguen una convención estable:

- título principal con `#`;
- introducción breve que delimita objetivo y alcance;
- desarrollo por bloques temáticos mediante `##`;
- explicaciones extensas en prosa, no solo listas;
- cierre con conclusión o síntesis final.

Si agregas nuevos documentos, conviene preservar esa misma estructura para mantener uniformidad de lectura y continuidad editorial.

## Tipo de mantenimiento esperado

Los cambios en esta carpeta suelen ser de naturaleza conceptual o de precisión documental. Normalmente implican:

- ampliar explicaciones técnicas;
- corregir formulaciones ambiguas;
- alinear terminología entre documentos;
- agregar nuevas secciones cuando aparezca una necesidad metodológica o una herramienta relevante.
