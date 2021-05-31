![](https://raw.githubusercontent.com/Elenadr/2020-2021-LTAW-Practicas/main/P3/wiki/p3.png)  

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
El html, y el css, son sencillos, no presentan ninguna dificultad especial.
Todas las imágenes necesarias para la visualización se encuentran en la carpeta [wiki](https://github.com/Elenadr/2020-2021-LTAW-Practicas/tree/main/P3/wiki) de la P3, subidas a github, no es necesario descargarlas.

## Back-end
En lo que se refiere al back, para programar el servidor web se ha utilizado nodejs. 
Hay un cliente y un servidor. Vamos a explicar el archivo relativo al server, ***chat-server.js***
Lo primero que se hace en el código es requerir los módulos que vamos a utilizar: socket.io, http, express, colors(para el terminal) y snakeNames. 
Después se define en una constante el puerto, siendo 9000, pero pudiendose cambiar sin tener que tocar más código según las necesidades del usuario.  

Una vez tenemos todo requerido, se crea la app web, el server y el servidor de websockets.
```node
const app = express();
const server = http.Server(app);
const io = socket(server);
```
Se inicializa una variable contador, para almacenar el número de usuarios conectados al chat.
Definimos desde donde queremos que parta el chat, es decir que abra chat.html.
Ahora vamos con la gestión de sockets io, se inica la conexión, aumentando el contador por cada nueva conexión, y dandole la bienvenida al usuario al que se le asigna un nombre aleatorio con el módulo snakeNames.  Avisa al resto de usuarios, si los hubiera, quien ha entrado en la sala.
```node
   counter += 1;
   socket.id =  snakeNames.random();
   socket.send('<b> APARECIUM! </b>' + "  "+  'Welcome to magic chat' + "  " + socket.id + "!" );
   socket.broadcast.emit('message', '<b> ALOHOMORA! </b>' + "  "+ "<i>" + socket.id  + "</i> " +'joins the chat. ');
```
Se define tambien el evento de desconexión que avisa que un usuario ha abandonado la sesión.
```node
    socket.on('disconnect', function(){
    console.log('** CONEXIÓN TERMINADA **'.yellow);
    counter -= 1;
    socket.broadcast.emit('message', '<b> EVANESCO! </b>' + "  "+ "<i>" +  socket.id  + " </i> " + 'left the chat. ');
  });  
```
Ahora definimos para reenviar todos los mensajes a los clientes conectados. Y especificamos que cuando el mensaje empieza por /, hay que entrar en este if, donde se define cada uno de los eventos. /help, /list, /hello y /date. Y en caso de que el mensaje no empiece por esto, se envía con normalidad. Para la fecha se ha utilizado el método Date de Javascript. Se valoró la idea de utilizar un paquete npm para la fecha, pero al existir el método date en js, no se consideró necesario.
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
Por último en el archivo ***chat-server.js***, se lanza el server http `server.listen(PUERTO);`

En cuanto al archivo ***cliente.js***, aquí recuperamos los elementos del html:
```node
const display = document.getElementById("display");
const msg_entry = document.getElementById("msg_entry");
const send = document.getElementById("send");
const audio = document.getElementById("audio");
```
Se crea el websocket para establecer la conexión con el server `const socket = io();`
Cada vez que se mande un mensaje de introduce un salto de línea:
```node
  socket.on("message", (msg_entry)=>{
  display.innerHTML += "<br> > " + msg_entry;
});
```
Se configura el envío de un mensaje por parte del cliente, cuando se pulse el botón send, o cuando se pulse intro.
```node
send.onclick = () => {
  if (msg_entry.value)
    socket.send(msg_entry.value);

  //-- Borrar el mensaje actual
  msg_entry.value = "";
}
//-- Al apretar el botón se envía un mensaje al servidor
msg_entry.onchange = () => {
  if (msg_entry.value)
    socket.send(msg_entry.value);
  
  //-- Borrar el mensaje actual
  msg_entry.value = "";
}
```
Y en el archivo ***client.js*** eso sería suficiente. ¡Estamos listos para chatear!
# Manual de usuario
Para poner en marcha el magic chat...

1. Lo primero que tienes que hacer es descargar la carpeta chat de mi repo: 

     *  Como siempre te dejo el camino [enlace.](https://minhaskamal.github.io/DownGit/#/home?url=https://github.com/Elenadr/2020-2021-LTAW-Practicas/tree/main/P3/Chat) de descarga.

     * Si esta opción no funcionara...
Dentro de mi repositorio en la [P3](https://github.com/Elenadr/2020-2021-LTAW-Practicas/tree/main/P3) tendrás que descargarte toda la carpeta aunque solo se necesita la carpeta **Chat**, las demás puedes borrarlas.
2. Una vez que tengas la carpeta descargada, hay que descomprimirla. Ahora, abre un terminal, y metete en el path de la carpeta Chat.  Una vez en el path, ejecutar:
>npm install  
Para que se instalen todos los módulos necesarios.

>node chat-server.js

![](https://github.com/Elenadr/2020-2021-LTAW-Practicas/blob/main/P3/wiki/shell.png)

4. Ahora viene lo divertido, abre un navegador, preferiblemente Mozilla Firefox, y escribe lo siguiente:  
> 127.0.0.1:9000/ 
o bien
> localhost:9000
5. ¡Tachaaaan! Bienvenido al Chat Mágico.   

![](https://raw.githubusercontent.com/Elenadr/2020-2021-LTAW-Practicas/main/P3/wiki/chat.png)  

6. Lo suyo es que te pongas a chatear, a ver quién hay online, pero te voy a enseñar algunas funciones:  
 * Uso y funcionamiento de los comandos(/hello, /date, /help & /list).  

![](https://github.com/Elenadr/2020-2021-LTAW-Practicas/blob/main/P3/wiki/comandos.gif)    

 * Aviso de conexiones. Cuando un usuario abre el chat, se avisa a los demás.  

![](https://github.com/Elenadr/2020-2021-LTAW-Practicas/blob/main/P3/wiki/establecimiento.gif)  

  
 * Envío y recepción de mensajes. Aviso de desconexión.

 ![](https://github.com/Elenadr/2020-2021-LTAW-Practicas/blob/main/P3/wiki/fin.gif)  



Más o menos te he enseñado todo. ¡Esperamos que disfrutes mucho de nuestro chat! ¡Entra cuando quieras!
Hasta entonces...
Travesura realizada.

# Mejoras
Se han implementado ciertas mejoras en la realización de esta práctica, algunas visibles y otras no tanto.
## Front
Se le ha dado un estilo personalizado con la temática que ya es habitual en mi github. Como decimos los potterheads, ALWAYS.

## Back
En la parte del back, dos mejoras principalmente.
La primera es que, cuando se envía un mensaje se reproduce un sonido, asi que asegurate de tener los permisos de sonido activados en tu navegador. EVERYBODY SOUND ON!
Se ha implementado en el client.js, importando el audio, y con la línea `audio.play()` cada vez que se pulse intro o se pinche send.

La segunda mejora se ha implementado ayudandonos de un npm, concretamente el de snake names, que asigna nombres aleatorios a los usuarios identificandolos. Quién está en el magic Chat, siempre es una sorpresa. Dos líneas fundalmente en el chat-server.js para que esto funcione:   
`const snakeNames = require('snake-names');`
`socket.id =  snakeNames.random();`
 
Hasta aquí la aventura 3, nos leemos en el último capítulo.  

# Autor
* [Elena María del Río](https://github.com/Elenadr)
# Licencia
<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Licencia de Creative Commons" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/80x15.png" /></a><br />Este obra está bajo una <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">licencia de Creative Commons Reconocimiento-CompartirIgual 4.0 Internacional</a>.  


