# Guía de uso

La API permite consultar el catálogo de artículos. La dirección base en local es `http://localhost:8080`. Los endpoints son de solo lectura y no requieren iniciar sesión ni enviar tokens.

## Desde el navegador

Abre cualquiera de estas direcciones mientras la API esté ejecutándose:

- `http://localhost:8080/api/articulos` para ver el catálogo completo.
- `http://localhost:8080/api/articulos/1/basico` para ver los datos básicos del artículo 1.
- `http://localhost:8080/api/articulos/3/basico` para comprobar el caso de artículo agotado.
- `http://localhost:8080/api/articulos/99/basico` para comprobar el caso de artículo inexistente.

## Con curl

```bash
curl -i http://localhost:8080/api/articulos
curl -i http://localhost:8080/api/articulos/1/basico
curl -i http://localhost:8080/api/articulos/3/basico
curl -i http://localhost:8080/api/articulos/99/basico
```

`-i` muestra también el código HTTP. El artículo 3 tiene stock cero y la respuesta incluye `"mensaje": "Agotado"`. El ID 99 no existe y devuelve `404 Not Found` sin cuerpo.

## Con Postman

1. Crea una petición nueva y elige el método `GET`.
2. Introduce una de las direcciones anteriores.
3. No hace falta configurar autenticación, cabeceras especiales ni cuerpo.
4. Pulsa **Send** y revisa el estado y el JSON de respuesta.

## Códigos de respuesta

| Código | Significado |
|---|---|
| `200 OK` | La petición terminó correctamente. |
| `404 Not Found` | No existe un artículo con ese ID. |

## Errores frecuentes

- **No se puede conectar a `localhost:8080`:** comprueba que la API haya arrancado y que estés usando el puerto 8080.
- **Falla la conexión con PostgreSQL:** revisa que PostgreSQL esté ejecutándose, que la base de datos `almacen` exista y que `DB_PASSWORD` tenga la contraseña correcta. `DB_HOST`, `DB_NAME` y `DB_USER` se pueden ajustar mediante variables de entorno.
- **No tienes PostgreSQL instalado:** inicia la API con el perfil `h2`, que usa una base de datos en memoria: `./mvnw spring-boot:run -Dspring-boot.run.profiles=h2`.
- **Recibes un 404:** confirma que la ruta y el ID estén escritos correctamente. El 404 del endpoint básico indica que el artículo no existe.

Las credenciales de base de datos las usa la aplicación en el servidor; no se envían desde el cliente a estos endpoints.
