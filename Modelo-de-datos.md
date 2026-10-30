<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Modelo de datos</span></h1><p><span>La API trabaja con una sola tabla, </span><code><span>articulo</span></code><span>. Cada fila es un producto del catálogo.</span></p>
Campo | Tipo SQL | Tipo Java | Obligatorio | Descripción
-- | -- | -- | -- | --
id | INTEGER (clave primaria) | Integer | Sí | Identificador único del artículo
nombre | VARCHAR(100) | String | Sí | Nombre comercial, por ejemplo "Bolígrafo azul"
precio | REAL | Float | Sí | Precio unitario en euros, sin IVA
stock | INTEGER | Integer | Sí | Unidades disponibles. 0 significa agotado
categoria | VARCHAR(50) | String | Sí | Tipo de producto: papelería u oficina

<p><span>La tabla se crea con </span><code><span>schema.sql</span></code><span> y los datos se cargan con </span><code><span>data.sql</span></code><span> cada vez que arranca la API.</span></p></body></html><!--EndFragment-->
</body>
</html>