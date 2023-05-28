# Tienda mejorada

## Documentación técnica

En esta práctica he mejorado en algunos aspectos la tienda de la práctica 1.
Básicamente, he creado un servidor que escucha en el puerto 9000, y que manda todos los archivos que requiere el cliente.
Las mejoras sobre la tienda de la práctica 1 es añadir una página personalizada para cada funko (cada producto), posibilidad de hacer log in como usuario usando cookies, implementación de un botón de compra en los productos, y un listado en json de los productos y sus características, y la posibilidad de acceder a él con /productos.

La estructura del servidor:
* Utiliza los módulos http, url y fs.
* Utiliza el puerto 9000 como puerto de escucha.
* La función de retrollamada del servidor se crea con createServer.
* El servidor analiza el recurso que el cliente solicita, se comprueba la extensión de dicho recurso y se le asigna el mime correspondiente.
* El servidor utiliza fs.readFile para llevar a cabo la lectura asíncrona de los ficheros, donde devuelve 404 Not Found si no encuentra la página o 200 OK si la recibe, para esto se utiliza res.writeHead().
* Se usan las cookies, con la cabecera Set-Cookie, y así podemos acceder como usuarios.
* Se activa el servidor con server.listen(PUERTO).

## Interfaz de la tienda
La tienda es de Funkos. El guión de la práctica exige que aparezcan mínimo tres productos. Yo he introducido tres temáticas (Pokémon, Star Wars y Marvel) y en cada temática tres funkos. Cada temática tiene su propia página html, su propia página de estilo css. Al inicializar la tienda, aparece la página principal, que tiene su propia página html y css. Si se pide un recurso que no existe, aparece la página de error, que tiene también su propia página html y css. En la página principal, aparecen los tres iconos de las temáticas, y al pinchar en uno de ellos, aparece la página con los tres funkos de dicha temática. Se puede pulsar cada funko, donde te lleva a una página web con sus características y su botón de compra (práctica incompleta, al pulsar el botón de compra, te lleva a una página de error.)

## Manual de usuario
Para poder navegar correctamente por la tienda, los pasos son los siguientes:
1. Instalar node.js en tu ordenador.
2. Descargar la carpeta P1 de este mismo repositorio para tener todos los archivos necesarios (las carpetas L5 y S6 no son necesarias).
3. Abrir el terminal, escribir la ruta donde se encuentran los archivos que acabas de descargar, y escribir el comando: **node tienda.js**
Saldrá este mensaje: Servidor iniciado en http://localhost:9000
4. Abrir cualquier navegador (en esta práctica recomiendo Firefox), y escribir: localhost:9000
5. Estarás en la página principal, donde aparecen tres opciones a elegir: Familia Pokémon, Familia Star Wars y Familia Marvel. Para escoger una de ellas, puedes pulsar sobre el nombre de la familia o sobre su logo. Al pulsarlo, aparecerán los tres funkos de cada familia con su precio. Arriba a la izquierda aparece el icono de Home, para poder volver a la página principal.
6. Arriba a la derecha, aparece el logo de registro de usuario, donde si pinchamos, aparece la página de inicio de sesión. Tendrás que introducir uno de los usuarios descritos en la página json. Hay dos opciones:
* Usuario: claudio y contraseña: 1234
* Usuario: pelinpe y contraseña: 4567
7. Al acceder como usuario, no influye en el funcionamiento de la tienda.
8. Podemos acceder a una lista de los productos, escribiendo en el navegador: localhost:9000/productos. Recomiendo visualizar esto en Firefox.
9. Si pinchamos en un funko, y después en el botón de compra, nos llevará a una página de error 404. No he implementado más funciones...
10. En la página de un funko, arriba a la izquierda, tenemos la opción de volver para atrás con el botón de la flechita, o a la página principal con el botón de la casita. 


## Mejoras
1. He implementado más de tres productos, en total hay 9.
2. El registro es con usuario y contraseña.
3. Añadido estilos css.

## Autor
[Claudiu Ionut Nica](https://github.com/claudio07madrid)

##  Licencia
![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)