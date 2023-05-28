# Chat con Electron

## Documentación técnica

En esta práctica he convertido el servidor de chat de la práctica 3 en una aplición Electron nativa.
La aplicación muestra la siguiente información: 
* Versión de node
* Versión de Electron
* Versión de Chrome
* URL a la que se deben conectar los clientes para chatear
* Los mensajes que llegan al servidor, del resto de usuarios
* Botón de pruebas para enviar un mensaje a todos los clientes conectados (Test)

Para que la aplicación de chat funcione correctamente, se necesitan los siguientes archivos:
* main.js: Archivo principal que funciona como servidor, proceso principal.
* index.js: Archivo que gestiona la interfaz gráfica de la aplicación, proceso de renderizado.
* index.html: Archivo que da estructura al proceso de renderizado.
* style.css & style_chat.css: Archivo que da el estilo al proceso de renderizado.
* package.json y package-lock.js:  archivos que contienen las dependencias de la aplicación.

Las dependencias necesarias para esta práctica son:
* electron
* socket.io
* express
* ip
* http

La alicación se divide en dos procesos:

### Proceso principal

- **main.js **se encarga de arrancar la aplicación, así como de lanzar los navegadores y gestionar los procesos de renderizado. 
- Partimos del servidor que creamos en la P3, el archivo **chat-server.js**. A raíz de este archivo, vamos añadiendo las modificaciones necesarias.
- Se importan las dependencias antes mencionadas.
- Se crea el punto de entrada a la aplicación donde se ejecuta la función ready cuando electron está listo.
- Se define la estructura de la ventana de la aplicación.
- Se define el botón de test, donde se manda un mensaje de prueba a todos los usuarios participantes en el chat.

### Proceso de renderizado

- **index.js** en este archivo se cargan los módulos de electron y se obtienen los valores enviados de todo el proceso principal con el comando ipc.Renderer.on(). 
- Y con el comando ipcRenderer.invoke() enviamos un mensaje al proceso principal cada vez que pulsamos el bóton de mensaje de prueba (Test).

## Manual de usuario
Para poder chatear con mi aplicación de Electron  hay que seguir los siguientes pasos:

1. Descargar la carpeta P4 de mi repositorio.
2. En el terminal, introducir la ruta donde se encuentran los archivos descargados, e instalar los paquetes de node necesarios con los siguientes comandos:
- npm i electron
- npm i socket.io
- npm i express
- npm i ip
- npm i colors
3. Una vez instalados todos los paquetes, introducir en el mismo terminal el siguiente comando: **npm start**
4. Esperar unos instantes a que se inicialize la aplicación del chat. En la ventana de la aplicación, debe aparecer la información de Arquitectura, Plataforma, Directorio, Versión de Node, Versión de Chrome y Versión de Electron, la IP, el número de usuarios conectados al chat, el botón de Test y el display donde aparecerá la conversación.
5. Abrir un navegador e introducir la dirección: localhost:9000. Aparecerá una página donde hay que pulsar el botón de "EMPIEZA A CHATEAR". 
6. Al pulsar ese botón, aparecerá la página principal del chat. Podemos introducir un nombre de usuario en la caja que pone: "Introduce el nombre de usuario". Si no introducimos ningún nombre de usuario, los mensajes que envíe ese cliente aparecerán como "Anónimo". 
7. Recomiendo abrir más de una pestaña y escribir la dirección "localhost:9000" y seguir el paso número 6, para así tener una conversación de chat con varios usuarios. Una vez que todos los clientes hayan escogido el nickname, pueden empezar a escribir sus mensajes. 
8. Los mensajes que se escriban aparecerán en el display de la aplicación. Si pulsamos el botón de Test, el servidor mandará un mensaje de prueba a todos los clientes conectados en ese momento ("Hola a todos").
9. Al igual que en la práctica 3, podemos seguir consultando los comandos de /help, /list, /hello y / date. Introduciendo los distintos comandos, podrás ver el número de usuarios conectados (/list), un saludo personalizado (/hello) y consultar la fecha actual (/date).
10. La práctica sigue teniendo las funcionalidades de avisar cada vez que un usuario nuevo se ha conectado y cada vez que un usuario nuevo se ha desconectado.


## Mejoras
1. La aplicación muestra más información del sistema: Arquitectura, plataforma y el directorio de la aplicación.
2. Añadido estilo css.

## Autor
[Claudiu Ionut Nica](https://github.com/claudio07madrid)

## Licencia
![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)
