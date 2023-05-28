# Chat con Websockets

## Documentación técnica
En esta práctica, he creado un chat sencillo por medio de Websockets. Para ello he implementado un servidor (fichero Chat-server.js), un cliente (fichero Chat-client.js), y la página donde se visualiza el chat (fichero Chat.html).
### Servidor
Para poder crear el servidor, primero he importado las siguientes dependencias:
- http
- express
- socket.io
- colors

La aplicación consiste en un programa servidor hecho en node.js, al que se conectan los clientes desde los navegadores. Cada vez que un usuario se conecte al servidor se le envia un mensaje de bienvenida, que sólo él puede ver, y auncia al resto de participantes que se ha conectado alguien nuevo.
Para el intercambio de datos entre los clientes y el servidor he utilizado la biblioteca socket.io. Además, la aplicación web utiliza el paquete express de Node.

Cada mensaje enviado por uno de los participantes es visible para el resto. El servidor se encarga de esta tarea. Además, el servidor responde a los siguientes comandos especiales. La respuesta sólo la ve el cliente que haya enviado el comando:

* /help: Muestra una lista con todos los comandos soportados
* /list: Devuelve el número de usuarios conectados
* /hello: El servidor devuelve un saludo
* /date: Muestra la fecha

Cuando el servidor detecta que llega un mensaje que empieza por el carácter '/', lo interpreta como un comando y lo procesa (pero no lo envia al resto de usuarios del chat). El resto de mensjaes que no sean comandos sí los re-envía a los participantes del chat.

### Cliente

En la parte del cliente he obtenido los elementos de la interfaz, he declarado la variable user_msg_entry, que es el nombre del usuario que está en el chat, por defecto si no se introduce ningún nombre es 'Anonimo'.

Después se crea el websocket, se recibe el mensaje y se muestra por pantalla. Al pulsa enter, se envía mensaje al servidor y el mensaje actual se borra para poder seguir escribiendo nuevos mensajes.

## Manual de usuario

Para poder utilizar correctamente el chat, hay que seguir los siguientes pasos:

1. Descargar mi repositorio de la práctica 3 (la carpeta S9 no es necesaria).
2. Introducir los siguientes comandos en el terminal, en la ruta de los archivos que acabas de descargar, para así descargar los módulos necesarios:
* npm i websocket
* npm i express
* npm i socket.io
* npm i colors
3. En el mismo terminal, ejecutar el servidor con el siguiente comando: node chat-server.js
4. Abrir un navegador. Yo he hecho las pruebas tanto en Chrome como en Firefox, y en las dos funciona correctamente. Introducir en el cuadro de búsqueda del navegador la siguiente dirección: localhost:9000
5. Se abrirá una página donde tienes que pulsar en el botón de empezar a chatear.
6. Te llevará a la página del chat, donde tienes que introducir un nombre de usuario. Si no introduces ninguno, mandarás mensajes como "Anonimo".
7. Te recomiendo que abras mas de una pestaña con la misma dirección "localhost:9000" para que puedas simular un chat entre más personas. 
8. Escribe los mensajes en la caja donde pone "Escribe aquí los mensajes", y ya se estarán viendo en los demás usuarios y en el terminal.
9. Si quieres desconectar a un usuario, basta con cerrar la pestaña del navegador de dicho usuario. Aparecerá un mensaje en los demás clientes conectados de aviso: "UN CLIENTE SE HA DESCONECTADO". También se notifica cada vez que un nuevo cliente se conecta al chat.
10. Puedes consultar los comandos especiales que tiene el chat con /help. Introduciendo los distintos comandos, podrás ver el número de usuarios conectados (/list), un saludo personalizado (/hello) y consultar la fecha actual (/date). 

## Mejoras
1. Los usuarios pueden tener nicknames.
2. El saludo con /hello es personalizado para cada cliente, es decir, en el saludo aparece el nickname del cliente.
3. Cada vez que se desconecta un usuario, aparece un mensaje a los demás usuarios de que un cliente se ha desconectado.

## Autor
[Claudiu Ionut Nica](https://github.com/claudio07madrid)

##  Licencia
![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)
