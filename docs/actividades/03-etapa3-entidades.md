# Etapa 3: Extracción de Entidades, Atributos e Identificadores

[⬅ Volver al índice](00-introduccion.md) · Semana 2 · Material oficial: [Semana 2](../SEMANA_2_V1_PRO202.pdf)

## Objetivo de la etapa

Transformar el lenguaje natural de los Requerimientos Funcionales (RF) en los componentes estructurales de una base de datos: **entidades, atributos y claves primarias**.

## Instrucciones paso a paso

### Paso 1: Análisis gramatical de requerimientos

Tomen los Requerimientos Funcionales (RF) redactados en la Etapa 2 y realicen la siguiente extracción:

- **Sustantivos clave → Entidades** (ejemplo: Cliente, Producto, Comanda).
- **Propiedades/características → Atributos** (ejemplo: Nombre, Precio, Stock).
- **Verbos → Relaciones** (ejemplo: Compra, Contiene, Atiende).

### Paso 2: Documentación del diccionario de datos inicial

En un archivo `docs/diccionario_entidades.md`, creen una tabla formal con el siguiente formato para cada entidad identificada:

| Entidad | Atributo | Tipo de Dato Sugerido | Identificador (PK) | Descripción |
| :---- | :---- | :---- | :---- | :---- |
| **PRODUCTO** | Cod_Producto | Integer / Serial | Sí (PK) | Código único del producto |
| **PRODUCTO** | Nombre_Prod | Varchar(50) | No | Nombre comercial del plato/bebida |
| **PRODUCTO** | Precio_Unidad | Numeric(8,2) | No | Precio de venta |

## Siguiente paso

Continúa con la [Etapa 4: Modelamiento Entidad-Relación y Normalización](04-etapa4-der-normalizacion.md).
