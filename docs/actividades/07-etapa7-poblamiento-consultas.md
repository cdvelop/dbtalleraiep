# Etapa 7: Poblamiento DML e Interrogación de Datos (SQL SELECT / JOIN)

[⬅ Volver al índice](00-introduccion.md) · Semana 4 · Material oficial: [Semana 4](../SEMANA_4_VF_PRO202.pdf)

## Objetivo de la etapa

Cargar datos de prueba que simulen la operación real del restaurante y construir consultas SQL que respondan a necesidades críticas del negocio.

## Instrucciones paso a paso

### Paso 1: Poblamiento de datos (`poblar_tablas.sql`)

Elaboren un script con sentencias `INSERT INTO` que cargue:

- Al menos 5 registros por tabla maestra (Categorías, Productos, Garzones, Mesas).
- Al menos 10 registros de transacciones (Ventas/Comandas y sus detalles).

### Paso 2: Consultas de valor de negocio (`consultas_restaurante.sql`)

Redacten las consultas SQL para resolver 4 preguntas típicas que se haría el dueño del restaurante:

1. ¿Cuál es el plato más vendido del mes? (`SELECT`, `SUM`, `GROUP BY`, `ORDER BY`).
2. ¿Cuánto vendió cada garzón en un día específico? (`JOIN` entre Garzón, Comanda y Pago).
3. ¿Qué insumos están por debajo del stock mínimo? (`WHERE stock < stock_minimo`).
4. Listado de comandas emitidas con su respectivo detalle de platos y precios.

## Siguiente paso

Continúa con la [Etapa 8: Integración Final en GitHub y Defensa Técnica](08-etapa8-integracion-defensa.md).
