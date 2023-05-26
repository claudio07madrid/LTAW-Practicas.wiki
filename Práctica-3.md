# Chat con Websockets

## Documentación técnica
En esta práctica, he creado un chat sencillo por medio de Websockets. Para ello he implementado un servidor, un cliente, y la página donde se visualiza el chat con su estilo css.
### Servidor
Para poder crear el servidor, primero he importado las siguientes dependencias:
- http
- express
- socket.io
- colors

La aplicación consiste en un programa servidor hecho en node.js, al que se conectan los clientes desde los navegadores. Cada vez que un usuario se conecte al servidor se le envia un mensaje de bienvenida, que sólo él puede vrt, y auncia al resto de participantes que se ha conectado alguien nuevo.
Para el intercambio de datos entre los clientes y el servidor he utilizado la biblioteca socket.io. Además, la aplicación web utiliza el paquete express de Node.

Cada mensaje enviado por uno de los participantes es visible para el resto. El servidor se encarga de esta tarea. Además, el servidor responde a los siguientes comandos especiales. La respuesta sólo la ve el cliente que haya enviado el comando:

* /help: Muestra una lista con todos los comandos soportados
* /list: Devuelve el número de usuarios conectados
* /hello: El servidor devuelve un saludo
* /date: Muestra la fecha