# Introducción a la Actividad

[⬅ Volver al índice principal](../../README.md)

## Objetivo general

Esta actividad busca que practiques, de principio a fin, el ciclo completo de **análisis y diseño de bases de datos**: desde escuchar a un cliente que no sabe describir técnicamente su problema, hasta entregar un motor de base de datos funcional que responde preguntas reales de su negocio.

Trabajarás sobre dos frentes en paralelo:

1. Un **caso simulado** dentro del curso, donde cada grupo actúa como cliente de un negocio ficticio y como proveedor del negocio de otro grupo.
2. Un **caso real**: la visita guiada a un restaurante, donde aplicarás lo aprendido en la simulación con un cliente de verdad.

## Metodología: doble rol Cliente / Proveedor

Cada grupo asume **dos roles a la vez**:

- **Cliente (dueño del negocio):** describe un problema real de su empresa relacionado con el manejo de información, sin usar jerga técnica de bases de datos.
- **Proveedor (estudio de desarrollo):** analiza el problema de **otro** grupo, le hace preguntas de aclaración, levanta requerimientos y diseña la solución.

Este cruce obliga a practicar dos habilidades que rara vez se entrenan juntas: **explicar** un problema de negocio y **traducirlo** a un modelo de datos.

## ¿Qué te aporta esto como futuro Analista de Sistemas?

| Habilidad que practicas | Dónde se usa en el mundo real |
| :--- | :--- |
| Levantar requerimientos con un cliente que no habla en términos técnicos | Reuniones de levantamiento, entrevistas de descubrimiento |
| Distinguir requerimientos funcionales de no funcionales | Documentos de especificación (SRS/ERS) en cualquier proyecto de software |
| Modelar entidades, atributos y relaciones a partir de lenguaje natural | Diseño de bases de datos, modelado de dominio |
| Normalizar un esquema (1FN, 2FN, 3FN) | Evitar redundancia y anomalías en sistemas de producción |
| Escribir DDL y DML en SQL | Implementación real de cualquier sistema con persistencia de datos |
| Usar Git/GitHub con ramas, forks, Issues y Pull Requests | Flujo de trabajo estándar en la industria del software |
| Hacer una entrevista de terreno y tomar notas útiles | Consultoría, levantamiento en terreno, trabajo con clientes PyME |

En resumen: al terminar el ramo no solo sabrás escribir `CREATE TABLE`, sino **todo el proceso previo** que determina si esa tabla realmente sirve para el negocio.

## Cómo usar este repositorio

- El [índice de etapas](../../README.md#índice-de-actividades) en el README de la raíz es tu mapa de navegación semana a semana: vuelve ahí para saltar a la etapa que corresponde.
- Cada etapa tiene su propio archivo con objetivo y pasos a seguir.
- Los artefactos que produzcas (`docs/mi_problema.md`, `docs/requerimientos.md`, scripts `.sql`, etc.) se crean en **tu** repositorio o en el de tu grupo cliente, según indique cada paso.
- El `README.md` de la raíz de **tu** repositorio de grupo es tu portafolio final: ahí deben quedar enlazados todos los entregables (ver [Etapa 8](08-etapa8-integracion-defensa.md)).
