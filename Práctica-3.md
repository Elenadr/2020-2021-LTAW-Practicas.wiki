![](https://raw.githubusercontent.com/Elenadr/2020-2021-LTAW-Practicas/main/P1/wiki/p1-2.png)  

# Índice de contenidos 
* [Documentación Técnica](#documentación-técnica)  
    * [Front-end](#front-end)
    * [Back-end](#back-end)
* [Manual de usuario](#manual-de-usuario)  
* [Mejoras](#mejoras)
   * [Front](#front)
   * [Back](#back)
* [Autor](#autor)
* [Licencia](#licencia)
# Documentación técnica
## Front-end
En cuanto al front, se ha llevado a cabo con las herramientas aprendidas en CSAI, se ha creado una página html, con su correspondiente documentos de estilo en css.  
Todas las imágenes necesarias para la visualización se encuentran en la carpeta [wiki](https://github.com/Elenadr/2020-2021-LTAW-Practicas/tree/main/P3/wiki) de la P3, subidas a github, no es necesario descargarlas.

## Back-end
En lo que se refiere al back, para programar el servidor web se ha utilizado nodejs. 
Lo primero que se hace en el código es requerir los módulos que vamos a utilizar: socket.io, http, express, colors(para el terminal) y snakeNames. 
Después se define en una constante el puerto, siendo 9000, pero pudiendose cambiar sin tener que tocar más código según las necesidades del usuario.  

Una vez tenemos todo reuerido, se crea la app web, el server y el servidor de websockets.
```node
const app = express();
const server = http.Server(app);
const io = socket(server);
```
Se inicializa una variable contador, para almacenar el número de usuarios conectados al chat.
Definimos desde donde queremos que parta el chat, es decir que abra chat.html.
Ahora vamos on la gestión de sockets io, se inica la conexión, aumentando el contador por cada conexión, y dandole la bienvenida al usuario al que se le asigna un nombre aleatorio con el módulo snakeNames.  Avisa al resto de usuarios si los hubiera quien ha entrado en la sala.
```node
   counter += 1;
   socket.id =  snakeNames.random() ;
   socket.send('<b> APARECIUM! </b>' + "  "+  'Welcome to magic chat' + "  " + socket.id + "!" );
   socket.broadcast.emit('message', '<b> ALOHOMORA! </b>' + "  "+ "<i>" + socket.id  + "</i> " +'joins the chat. ');
```
Se define tambien el evento de desconexión que avisa que usuario ha abanadonado la sesión.
```node
    socket.on('disconnect', function(){
    console.log('** CONEXIÓN TERMINADA **'.yellow);
    counter -= 1;
    socket.broadcast.emit('message', '<b> EVANESCO! </b>' + "  "+ "<i>" +  socket.id  + " </i> " + 'left the chat. ');
  });  
```
Ahora definimos para reenviar todos los mensajes a los clientes conectados. Y especificamos que cuando el mensaje empieza por /, hay que entrr en este if, donde se define cada uno de los eventos. /help, /list, /hello y /date. Y en caso de que el mensaje no empiece por eso, se envía con normalidad.
```node
  socket.on("message", (msg)=> {
    if (msg.startsWith("/")) {
      console.log("Ojo, es un comando".orange);
        if (msg == "/help") {
            socket.send(
              "Commands:" 
            + "<br>"+ 
            '<b> / help </b>' + "   " + 'Will show a list with all supported spells'
            + "<br>"+ 
            '<b> / list </b>' + "   " + 'Will return the number of connected magicians'
            + "<br>"+ 
            '<b> / hello </b>' + "   " + "The server will return the magic greeting"
            + "<br>"+ 
            '<b> / date </b>' + "   " + "It will return the date");
        }else if (msg == "/list") {
            socket.send("Magicians in the chat: " + "<b>"+ counter + "</b>");
        }else if (msg == "/hello") {
            socket.send("Welcome! Like Hagrid told Harry: "  + "<b> You are a wizard </b>");
        }else if (msg == "/date") {
            let now= new Date();
            console.log("date".green + 'La fecha actual es',now);
            socket.send("Today is:  <b>" + now + "</b>");
            
        }else{
          console.log("Out muggle".purple);
        }    
    }else{
      console.log("Mensaje Recibido!: " + socket.id + msg.blue);

      //-- Reenviarlo a todos los clientes conectados
      
      io.send("<b>" + socket.id + "</b> : "  + msg);
      
    }
  });
```
Por último en el archivo chat-server.js, se lanza el server httl `server.listen(PUERTO);`

En cuanto al archivo cliente.js, aquí recuperamos los elementos del html:
```node
const display = document.getElementById("display");
const msg_entry = document.getElementById("msg_entry");
const send = document.getElementById("send");
const audio = document.getElementById("audio");
```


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
# Licencia
<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Licencia de Creative Commons" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/80x15.png" /></a><br />Este obra está bajo una <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">licencia de Creative Commons Reconocimiento-CompartirIgual 4.0 Internacional</a>.  


