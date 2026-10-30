# Modelo de datos

La API usa una tabla, `articulo`. Cada fila representa un producto del catálogo.

| Campo | Tipo SQL | Tipo Java | Obligatorio | Descripción |
|---|---|---|---|---|
| `id` | `INTEGER` | `Integer` | Sí | Identificador único y clave primaria. |
| `nombre` | `VARCHAR(100)` | `String` | Sí | Nombre comercial del artículo. |
| `precio` | `REAL` | `Float` | Sí | Precio unitario en euros, sin IVA. |
| `stock` | `INTEGER` | `Integer` | Sí | Unidades disponibles. Cero significa agotado. |
| `categoria` | `VARCHAR(50)` | `String` | Sí | Tipo de producto, por ejemplo papelería u oficina. |

`schema.sql` crea la tabla y `data.sql` inserta los datos de ejemplo al iniciar la aplicación.

## Datos de ejemplo

| ID | Nombre | Precio | Stock | Categoría |
|---:|---|---:|---:|---|
| 1 | Bolígrafo azul | 0,45 € | 500 | papelería |
| 2 | Cuaderno A4 cuadriculado | 2,10 € | 120 | papelería |
| 3 | Grapadora metálica | 8,95 € | 0 | oficina |
| 4 | Paquete 500 folios A4 | 4,80 € | 60 | oficina |
| 5 | Rotulador fluorescente | 0,95 € | 0 | papelería |

La API devuelve estos campos en `GET /api/articulos`. En `GET /api/articulos/{id}/basico` devuelve solo `id`, `nombre` y `stock`, y añade `mensaje: "Agotado"` cuando `stock` es cero.
