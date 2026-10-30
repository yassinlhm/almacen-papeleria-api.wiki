<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Guía de uso</span></h1><p><span>Antes de nada, arranca la API (ver README). Por defecto escucha en </span><code><span>http://localhost:8080</span></code><span>.</span></p><h2><span>Desde el navegador</span></h2><p><span>Escribe la URL en la barra de direcciones y pulsa Enter:</span></p><ul><li><p><a href="http://localhost:8080/api/articulos"><span>http://localhost:8080/api/articulos</span></a></p></li><li><p><a href="http://localhost:8080/api/articulos/3/basico"><span>http://localhost:8080/api/articulos/3/basico</span></a></p></li></ul><p><span>El navegador muestra el JSON. Solo sirve para peticiones GET.</span></p><h2><span>Desde curl (terminal)</span></h2><pre><code><span>curl http://localhost:8080/api/articulos
curl -i http://localhost:8080/api/articulos/99/basico</span></code></pre><p><span>Con </span><code><span>-i</span></code><span> se ve también el código de estado (200, 404).</span></p><h2><span>Desde Postman</span></h2><ol start="1"><li><p><span>New → HTTP Request.</span></p></li><li><p><span>Método GET y URL </span><code><span>http://localhost:8080/api/articulos/1/basico</span></code><span>.</span></p></li><li><p><span>Send. Abajo aparecen el JSON y el código de estado.</span></p></li></ol><h2><span>Errores frecuentes</span></h2>
Error | Causa | Solución
-- | -- | --
Connection refused | La API no está arrancada | Arrancarla y esperar a "Started AlmacenApplication"
404 Not Found | El id no existe o la ruta está mal escrita | Usar un id del 1 al 5 y revisar la ruta
La API no arranca: password authentication failed | Falta DB_PASSWORD o es incorrecta | export DB_PASSWORD=... antes de arrancar, o usar el perfil h2
Port 8080 already in use | Ya hay otra API abierta | Cerrar la otra con Ctrl + C

</body></html><!--EndFragment-->
</body>
</html>