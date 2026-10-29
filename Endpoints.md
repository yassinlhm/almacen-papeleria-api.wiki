# Endpoints de la API

La API REST permite consultar los artículos del almacén de papelería.

## 1. Listar todos los artículos

- **Método:** GET
- **Ruta:** `/api/articulos`
- **Descripción:** Devuelve la lista completa de artículos del almacén.
- **Respuesta:** `200 OK`.

**Ejemplo de petición:**

```http
GET /api/articulos
```

## 2. Consultar un artículo por su identificador

- **Método:** GET
- **Ruta:** `/api/articulos/{id}/basico`
- **Descripción:** Devuelve el identificador, el nombre y el stock del artículo.
- **Respuesta:** `200 OK` si existe y `404 Not Found` si no existe.

### Ejemplo: artículo con stock disponible

**Petición:**

```http
GET /api/articulos/1/basico
```

**Respuesta:**

```json
{
"id": 1,
"nombre": "Bolígrafo azul",
"stock": 500
}
```

### Ejemplo: artículo agotado

**Petición:**

```http
GET /api/articulos/3/basico
```

**Respuesta:**

```json
{
"id": 3,
"nombre": "Grapadora metálica",
"stock": 0,
"mensaje": "Agotado"
}
```

### Ejemplo: artículo inexistente

**Petición:**

```http
GET /api/articulos/99/basico
```

**Respuesta:** `404 Not Found`, sin cuerpo.

## Resumen de endpoints

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/articulos` | Lista todos los artículos |
| GET | `/api/articulos/{id}/basico` | Consulta los datos básicos de un artículo |