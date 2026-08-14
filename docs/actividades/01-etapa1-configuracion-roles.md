# Etapa 1: Configuración de Roles y Definición del Problema

[⬅ Volver al índice](00-introduccion.md) · Semana 1

## Objetivo de la etapa

Configurar el entorno de trabajo en GitHub y redactar, en el rol de **Cliente**, el problema de negocio que tu grupo va a exponer.

## Instrucciones paso a paso

### Paso 1: Trabajo como Cliente (definir tu problema) — 5 pts

1. Creen un repositorio en GitHub (en la cuenta de un integrante; el resto hace *fork*) que se llame **exactamente igual** al alias de su grupo (ejemplo: `ROCKET`).
2. Dentro del repositorio, creen una carpeta `docs`.
3. En esa carpeta, redacten un archivo (ejemplo: `mi_problema.md`) describiendo detalladamente la problemática de su negocio.
   - **Requisito:** mínimo 10 líneas.

### Paso 2: Trabajo como Proveedor (solucionar el problema de otro) — 5 pts

1. Revisen en la tabla de asignaciones (entregada por el profesor en clase) qué grupo les corresponde como cliente.
2. Vayan al repositorio de ese grupo y hagan un **Fork**.
3. Dentro de la carpeta `docs` del repositorio de ese grupo, redacten un nuevo archivo con el **Análisis de Requerimientos** y la propuesta de solución técnica a su problema.
   - **Requisito:** mínimo 50 líneas (10 pts).
4. Envíen su trabajo mediante un **Pull Request** al repositorio original.

### Paso 3: Organizar el README principal — 5 pts

El `README.md` de la raíz de su propio repositorio debe funcionar como índice y debe contener, como mínimo, dos enlaces:

- **Enlace 1:** hacia el documento del problema redactado por ustedes mismos.
- **Enlace 2:** hacia el documento con la solución a su problema (aparecerá una vez que acepten el Pull Request del grupo proveedor).

## Ejemplo práctico

Supongamos que eres del Grupo **ROCKET**. Tu negocio es una editorial de juegos de mesa (tu problema), pero te contrataron como proveedor para resolver el problema de distribución de fruta del Grupo **TUTIFRITI**.

Tu repositorio `ROCKET` terminará con esta estructura en la carpeta `docs`:

- `editorial_juegos_problema.md` → creado por ustedes (mínimo 10 líneas).
- `distribucion_fruta_requerimientos.md` → creado por ustedes en el repositorio de TUTIFRITI (mínimo 50 líneas).

## Asignación de grupos, roles y temáticas

> La tabla con los integrantes reales, los alias de grupo y la asignación cliente ↔ proveedor de este semestre se entrega en clase / Blackboard. No se publica aquí porque este repositorio es público y contiene datos de estudiantes.

A modo de referencia, así luce la estructura de la tabla que reciben (sin datos personales):

| Grupo (alias) | Negocio (Cliente) | Grupo que los soluciona a ustedes | Grupo al que ustedes solucionan (Proveedor) |
| :---- | :---- | :---- | :---- |
| *(alias del grupo)* | *(rubro asignado)* | *(alias)* | *(alias)* |

## Siguiente paso

Continúa con la [Etapa 2: Especificación de Requerimientos](02-etapa2-requerimientos.md).
