# Etapa 6: Transición a Modelo Lógico y Script SQL DDL

[⬅ Volver al índice](00-introduccion.md) · Semana 3 · Material oficial: [Semana 3](../SEMANA_3_VF_PRO202.pdf)

## Objetivo de la etapa

Convertir el modelo conceptual ajustado tras la visita al restaurante en un **modelo relacional lógico** e implementarlo mediante código ejecutable en SQL.

## Instrucciones paso a paso

### Paso 1: Definición de convenciones de nombres

Apliquen la normativa de denominación estándar exigida por la institución:

- Nombres de tablas en plural o sustantivos representativos (ej: `Clientes`, `Platos`, `Detalle_Comandas`).
- Llaves primarias y foráneas identificables.
- Prefijos de restricciones: `CP_` (Clave Primaria), `IR_` (Integridad Referencial / Foránea), `CK_` (Check).

### Paso 2: Creación del script DDL (`crear_tablas.sql`)

Creen un archivo `.sql` en la raíz del repositorio que contenga los comandos `CREATE TABLE` con sus correspondientes tipos de datos, valores `NOT NULL`, llaves primarias, foráneas y restricciones `CHECK` (ej: que el precio de un plato sea mayor a 0).

## Siguiente paso

Continúa con la [Etapa 7: Poblamiento DML e Interrogación de Datos](07-etapa7-poblamiento-consultas.md).
