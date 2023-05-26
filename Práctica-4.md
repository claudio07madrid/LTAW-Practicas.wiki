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
* index.css --> Archivo que da el estilo al proceso de renderizado.
* package.json y package-lock.js:  archivos que contienen las dependencias de la aplicación.

Las dependencias necesarias para esta práctica son:
* electron
* socket.io
* express
* ip
* http






## Mejoras
1. La aplicación muestra más información del sistema: Arquitectura, plataforma y el directorio de la aplicación.
2. Añadido estilo css.