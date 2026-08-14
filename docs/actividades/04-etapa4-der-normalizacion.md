# Etapa 4: Modelamiento Entidad-Relación y Normalización (1FN, 2FN, 3FN)

[⬅ Volver al índice](00-introduccion.md) · Semana 2 · Material oficial: [Semana 2](../SEMANA_2_V1_PRO202.pdf)

## Objetivo de la etapa

Diseñar el **Diagrama Entidad-Relación (DER)** y garantizar que el esquema no tenga redundancias ni anomalías de actualización mediante el proceso de **normalización**.

## Instrucciones paso a paso

### Paso 1: Elaboración del DER y cardinalidades

Diseñen el diagrama Entidad-Relación considerando:

- Entidades fuertes y débiles.
- Cardinalidades mínimas y máximas: (0,1), (1,1), (1,N), (N:M).
- Representación gráfica de relaciones (Mermaid.js en Markdown, Draw.io o StarUML).

### Paso 2: Prueba de normalización

En el documento `docs/normalizacion.md`, el grupo debe justificar que su diseño cumple con las formas normales:

1. **1FN:** verificación de atributos atómicos (eliminar listas o celdas con múltiples teléfonos/ingredientes).
2. **2FN:** verificación de dependencia funcional completa respecto a la clave primaria.
3. **3FN:** eliminación de dependencias transitivas (ejemplo: no guardar Comuna y Ciudad asociadas a la clave del cliente si dependen de una tabla geográfica).

## Siguiente paso

Continúa con la [Etapa 5: Visita de Terreno al Restaurante](05-etapa5-visita-terreno.md).
