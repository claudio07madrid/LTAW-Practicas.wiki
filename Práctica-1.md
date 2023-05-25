# Tienda básica con Node
## Documentación técnica

En esta práctica he creado una tienda sencilla utilizando node.js
Básicamente, he creado un servidor que escucha en el puerto 9000, y que manda todos los archivos que requiere el cliente.
La estructura del servidor:
* Utiliza los módulos http, url y fs.
* Utiliza el puerto 9000 como puerto de escucha.
* La función de retrollamada del servidor se crea con createServer.
* El servidor analiza el recurso que el cliente solicita, se comprueba la extensión de dicho recurso y se le asigna el mime correspondiente.
* El servidor utiliza fs.readFile para llevar a cabo la lectura asíncrona de los ficheros, donde devuelve 404 Not Found si no encuentra la página o 200 OK si la recibe, para esto se utiliza res.writeHead().
* Se activa el servidor con server.listen(PUERTO).

