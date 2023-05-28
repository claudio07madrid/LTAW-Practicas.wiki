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

## Interfaz de la tienda
La tienda es de Funkos. El guión de la práctica exige que aparezcan mínimo tres productos. Yo he introducido tres temáticas (Pokémon, Star Wars y Marvel) y en cada temática tres funkos. Cada temática tiene su propia página html, su propia página de estilo css. Al inicializar la tienda, aparece la página principal, que tiene su propia página html y css. Si se pide un recurso que no existe, aparece la página de error, que tiene también su propia página html y css. En la página principal, aparecen los tres iconos de las temáticas, y al pinchar en uno de ellos, aparece la página con los tres funkos de dicha temática.

## Manual de usuario
Para poder navegar correctamente por la tienda, los pasos son los siguientes:
1. Instalar node.js en tu ordenador.
2. Descargar la carpeta P1 de este mismo repositorio para tener todos los archivos necesarios (las carpetas S2, S3, S4 y S5 no son necesarias).
3. Abrir el terminal, introducir la ruta donde se encuentran los archivos que acabas de descargar, y escribir: **node tienda.js**
Saldrá este mensaje: Servidor iniciado en http://localhost:9000
4. Abrir cualquier navegador, y escribir: localhost:9000
5. Estarás en la página principal, donde aparecen tres opciones a elegir: Familia Pokémon, Familia Star Wars y Familia Marvel. Para escoger una de ellas, puedes pulsar sobre el nombre de la familia o sobre su logo. Al pulsarlo, aparecerán los tres funkos de cada familia con su precio. Arriba a la izquierda aparece el icono de Home, para poder volver a la página principal. No se puede hacer nada, es una tienda básica, donde sólo aparecen los productos, no puedes comprarlos.

## Mejoras
1. He implementado más de tres productos, en total hay 9. 
2. Añadido estilos css.

## Autor
[Claudiu Ionut Nica](https://github.com/claudio07madrid)

##  Licencia
![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)