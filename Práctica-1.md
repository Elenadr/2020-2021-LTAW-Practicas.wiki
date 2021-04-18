![](https://raw.githubusercontent.com/Elenadr/2020-2021-LTAW-Practicas/main/P1/wiki/p1-2.png)  

# Índice de contenidos 
* [Documentación Técnica](#documentación-técnica)  
    * [Front-end](#front-end)
    * [Back-end](#back-end)
* [Manual de usuario](#manual-de-usuario)  
* [Mejoras](#mejoras)
* [Autor](#autor)
* [Páginas de interés](#páginas-de-interés)  
* [Licencia](#licencia)
# Documentación técnica
## Front-end
En cuanto al front, se ha llevado a cabo con las herramientas aprendidas en CSAI, se han creado varias páginas html, con sus correspondientes documentos de estilo en css. Importante observar el fondo de la web, que está en movimiento, se ha realizado con ayuda de Javascript.  
Todas las imágenes necesarias para la visualización se encuentran en la carpeta [wiki](https://github.com/Elenadr/2020-2021-LTAW-Practicas/tree/main/P1/wiki) de la P1, subidas a github, no es necesario descargarlas.

## Back-end
En lo que se refiere al back, para programar el servidor web se ha utilizado nodejs. 
Lo primero que se hace en el código es requerir los módulos que vamos a utilizar: http, fs y url. 
Después se define en una constante el puerto, siendo 9000, pero pudiendose cambiar sin tener que tocar más código segun las necesidades del usuario.  
Y posteriormente se define una constante llamada mime, para la carga correcta de las hojas de estilo, las imágenes y los iconos, es necesario definir una constante llamada mime. Los MIME Types son la manera estándar de mandar contenido a través de internet. Especifican a cada archivo con su tipo de contenido.  
Una vez tenemos todo definido, se crea el server.
```node
const server = http.createServer((req, res)
```
Dentro del server, tenemos `const objecturl = url.parse(req.url);` con ello pretendemos obtener las distintas partes de la url y así poder separar el recurso y el nombre del archivo html. Además se inicializa una variable con el nombre de la carpeta que tiene los html  `let camino='pages'+objecturl.pathname;` En nuestro caso los archivos, html y css se encuentran en la carpeta pages.  
Si en la url no viene ninguna página, redirigimos a main.html, nuestro sitio principal de la tienda. Es decir si se solicita desde el navegador http://127.0.0.1:9000/ , se muestra main.html.
```node
if (camino=='pages/')
      camino='pages/main.html';
```
Mediante el módulo fs, procedemos a comprobar la existencia o no del archivo solicitado.  
```node
    fs.stat(camino, error => {

      if (!error) {

        fs.readFile(camino, (error,contenido) => {
          if (error) {
            res.writeHead(500, {'Content-Type': 'text/plain'});
            res.write('Error interno');
            res.end();					
          } else {           
            const vec = camino.split('.');
            const extension=vec[vec.length-1];
            const mimearchivo=mime[extension];
            res.writeHead(200, {'Content-Type': 'mimearchivo'});
            res.write(contenido);
            res.end();
          }
        });
```

Se ejecuta read File para leer el contenido. El primer parámetro verifica el nombre del html(camino) y el segundo es una función que tiene los parametros error y contenido del archivo.
Si ha habido un error interno, se retorna código 500. Si no, hay que separar por el punto la constante camino, por eso se hace el split. Así, si hemos solicitado ollivander.html, nos separa en un lado ollivander y en otro html.
Se comprueba la extension, y se utiliza ahora mime. Se escribe en la cabecera el tipo de mime, según el que se haya leído, puede ser css, html, ico o simplemente un jpg, no hemos definido más porque para nuestra web no es necesario.  

Si no existe el archivo, entramos en el else, que realmente es el primero que se ejecuta.
```node
    }else{
            console.log("Recurso inexistente");
            fs.readFile('pages/fail.html',(error,contenido) => {
            res.writeHead(404, {'Content-Type': 'text/html'});
            res.write(contenido);    
            return res.end();
          });
```
Muestra el código de error 404, siempre devuelve un html, que va a ser nuestro fail.html.  
Por último, dos líneas, la primera para que el servidor escuche, y la segunda una traza de cpntrol en la consola para ver si el server está escuchando.
```node

server.listen(PUERTO);

console.log("Server On. Listening in port: " + PUERTO);
```
_Notesé que falta por explicar una parte del código, que es relativa a las mejoras, y se explicará en adelante._

# Manual de usuario
Sabemos que estas deseando ver nuestras ofertas, pero primero hay unos pasos a seguir:

1. Lo primero que tienes que hacer para disfrutar es descargar los archivos para ello tenemos dos opciones: 

     *  La primera es la más sencilla, te he preparado un enlace para que te sea más cómodo y no tengas que perderte demasiado en mi repositorio. No te preocupes, no te va a descargar nada raro, solo algo muy mágico. [Pincha aquí.](https://minhaskamal.github.io/DownGit/#/home?url=https://github.com/Elenadr/2020-2021-LTAW-Practicas/tree/main/P1/Tienda)  

     * Si esta opción no funcionara... Que con la tecnología ya se sabe que es algo habitual, te dejo el camino tedioso pero igualmente funcional.
Dentro de mi repositorio en la [P1](https://github.com/Elenadr/2020-2021-LTAW-Practicas/tree/main/P1) tendrás que descargarte toda la carpeta aunque solo necesitamos la carpeta Tienda, las demás puedes borrarlas.
2. Una vez que tengas la carpeta descargada, hay que descomprimirla. Ahora, abre un terminal, y metete en el path de la carpeta tienda una vez allí ejecuta el server. En mi caso está en Descargas asi que tengo que ejecutar los siguientes comandos:

![](https://raw.githubusercontent.com/Elenadr/2020-2021-LTAW-Practicas/main/P1/wiki/shell.png)  

4. Ahora viene lo divertido, abre un navegador, preferiblemente Mozilla Firefox, y escribe lo siguiente:  
> 127.0.0.1:9000/
5. ¡Tachaaaan! Bienvenido al Callejón Diagon, con la pandemia y los confinamientos, nos hemos visto obligados a modernizarnos y nos hemos pasado a la venta online. En nuestra página principal puedes encontrar acceso a tres de nuestras tiendas, vamos poco a poco, y en cada una de ella variedad de artículos.   

![](https://github.com/Elenadr/2020-2021-LTAW-Practicas/blob/main/P1/wiki/main.png?raw=true)  

6. Lo suyo es que te pierdas por la web y explores por tu cuenta (¡Para eso está!), cualquier botón puede llevarte a algún lado, recuerda que somos magos, pero te voy a enseñar un poco lo básico.  

 * Puedes acceder a las tiendas desde la pantalla principal, ver los articulos, y regresar siempre a Home, dando a la casita.  

![](https://github.com/Elenadr/2020-2021-LTAW-Practicas/blob/main/P1/wiki/ollivander.gif?raw=true)  

  
 * Desde cada artículo tienes un botón back, que te lleva a la subtienda y no a home.  

 ![](https://github.com/Elenadr/2020-2021-LTAW-Practicas/blob/main/P1/wiki/quidditc.gif?raw=true)  


 * Si intentas añadir al carrito o buscar un artículo te lleva a la página de error.  

![](https://raw.githubusercontent.com/Elenadr/2020-2021-LTAW-Practicas/main/P1/wiki/honeyduke.gif)  

Hasta aquí, algunas muestras de la funcionalidad básica, pero ya sabes, puedes investigar tocando todos los botones que se te ocurran y ver a donde te llevan. ¡Esperamos que disfrutes mucha nuestra tienda! ¡Entra cuando quieras!
Hasta entonces...
Travesura realizada.

# Mejoras
Se han implementado ciertas mejoras en la realización de esta práctica, algunas visibles y otras no tanto.
## Front
En la parte del front se han diseñado más productos de los que se pedían, tres subtiendas con 9 artículos en total.  
La mejora más significativa y laboriosa en el front-end, ha sido el fondo, que está realizado con css y javascript, y se encuentra en movimiento. Hay un archivo, el app.js, desde el que se pueden cambiar las propiedades del fondo. Como por ejemplo hacer que haya más partículas, que seán más grandes, o que una serie de líneas las una entre sí.

## Back
En la parte del back, dos mejoras principalmente.
La primera es que, se solicite el recurso que se solicite, sí es erróneo, nos devuelve la página de error.  A continuación gif demostrativo. Así pues también se puede visualizar en la consola que es un mensaje de error 404.  

![](https://raw.githubusercontent.com/Elenadr/2020-2021-LTAW-Practicas/main/P1/wiki/recurso_invalido.gif)  

La segunda es la que se sugería en el enunciado, crear una página html al vuelo al escribir el recurso ls. De nuevo un gif clarificatorio donde se muestra su funcionamiento y tanto la salida por consola, como en la página web. Obviamente cuando se detiene el servidor, la página web no se encuentra.    

![](https://raw.githubusercontent.com/Elenadr/2020-2021-LTAW-Practicas/main/P1/wiki/ls.gif)  

Hasta aquí la aventura 1, nos seguimos leyendo en próximos capítulos.  

# Autor
* [Elena María del Río](https://github.com/Elenadr)
# Páginas de interés
* [Harry Potter](https://harrypotter.fandom.com)
* [My Teaching Urjc](https://github.com/myTeachingURJC/2020-2021-LTAW/wiki/L3:-Practica-1_1)
# Licencia
<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Licencia de Creative Commons" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/80x15.png" /></a><br />Este obra está bajo una <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">licencia de Creative Commons Reconocimiento-CompartirIgual 4.0 Internacional</a>.  


