# Modelo de datos

La API trabaja con una sola tabla, `articulo`. Cada fila es un producto del catálogo.

| Campo | Tipo SQL | Tipo Java | Obligatorio | Descripción |
|---|---|---|---|---|
| id | INTEGER | Integer | Sí | Identificador único |
| nombre | VARCHAR(100) | String | Sí | Nombre del artículo |
| precio | REAL | Float | Sí | Precio en euros, sin IVA |
| stock | INTEGER | Integer | Sí | Unidades disponibles |
| categoria | VARCHAR(50) | String | Sí | Tipo de producto |

## Datos de ejemplo

| id | nombre | precio (€) | stock | categoria |
|---|---|---|---|---|
| 1 | Bolígrafo azul | 0,45 | 500 | papelería |
| 2 | Cuaderno A4 cuadriculado | 2,10 | 120 | papelería |
| 3 | Grapadora metálica | 8,95 | 0 | oficina |
| 4 | Paquete 500 folios A4 | 4,80 | 60 | oficina |
| 5 | Rotulador fluorescente | 0,95 | 0 | papelería |

La tabla se crea con `schema.sql` y los datos se cargan con `data.sql` cada vez que arranca la API.