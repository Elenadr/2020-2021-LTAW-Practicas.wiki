![](https://github.com/Elenadr/2020-2021-LTAW-Practicas/blob/main/P4/wiki/p4.png)  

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
En cuanto al front, se ha llevado a cabo con las herramientas aprendidas en CSAI.
El html, y el css, son sencillos, no presentan ninguna dificultad especial.
En el html, configurada la estructura, y en el css el estilo de todo.
En el html, se cargan el css, el index.js y el main.js.
## Back-end
Tenemos dos archivos js, index.js y main.js. Vamos a explicar el **main.js**. 

Lo primero que se hace en el código es requerir los módulos que vamos a utilizar: socket.io, http, express, colors(para el terminal) y snakeNames, hasta aquí nada nuevo, requerimos el módulo electron. ```const electron = require('electron');```
Después se define en una constante el puerto, siendo 9000, pero pudiendose cambiar sin tener que tocar más código según las necesidades del usuario.  

El código es muy similar al de la P3, ya que estamos reciclando el chat, que va a funcionar desde el navegador como en la P3. 
Otras novedades respecto al código de la P3 son el uso de ```let win = null;``` para acceder a la ventana principal.
Cad vez que queremos mandar información a la ventana principal usaremos una línea similar a la siguiente ```win.webContents.send('users', counter);```Sencillamente habrá que cambiar lo que queremos mandar, en este caso, buscamos mandar el número de usuarios por eso usamos la variable counter. También mandaremos el mensaje de conexión de un nuevo cliente, los mensajes que escriba cada cliente y los avisos de desconexión. Cuando un cliente ejecuta en el chat web los comandos, no lo envíamos a la ventana principal, es una información que solo se le brinda al cliente que la requiere.
```node
//------------------- GESTION SOCKETS IO
//-- Evento: Nueva conexion recibida
io.on('connect', (socket) => {
  
  console.log('** NUEVA CONEXIÓN **'.yellow + socket.id);

   //-- Le damos la bienvenida a través del evento 'hello'
   counter += 1;
    //-- Enviar numero de usuarios al renderer
   win.webContents.send('users', counter);
   socket.id =  snakeNames.random() ;
   socket.send('<b> APARECIUM! </b>' + "  "+  'Welcome to magic chat' + "  " + socket.id + "!" );
   win.webContents.send('msg_client', '<b> APARECIUM! </b>' + "  "+  'Welcome to magic chat' + "  " + socket.id + "!" );
  
     //-- Enviar mensaje de nuevo usuario a todos los usuarios
  io.send( '<b> ALOHOMORA! </b>' + "  "+ "<i>" + socket.id  + "</i> " +'joins the chat. ');

  //-- Enviar al render mensaje de conexion
  win.webContents.send('msg_client', '<b> ALOHOMORA! </b>' + "  "+ "<i>" + socket.id  + "</i> " +'joins the chat. ');

  //-- Evento de desconexión
  socket.on('disconnect', function(){
    console.log('** CONEXIÓN TERMINADA **'.yellow);
    counter -= 1;
    win.webContents.send('users', counter);

        //-- Enviar mensaje de desconexión de usuario a todos los usuarios
        io.send( '<b> EVANESCO! </b>' + "  "+ "<i>" +  socket.id  + " </i> " + 'left the chat. ');

        //-- Enviar al render mensaje de desconexion
        win.webContents.send('msg_client', '<b> EVANESCO! </b>' + "  "+ "<i>" +  socket.id  + " </i> " + 'left the chat. ');
  });  


  //-- Mensaje recibido: Reenviarlo a todos los clientes conectados
  socket.on("message", (msg)=> {
    //-- Enviar al render
    win.webContents.send('msg_client', socket.id + ': '  + msg);
    if (msg.startsWith("/")) {
     ...
     ...
    }else{
     ...  
    }
  });

});
//-- Lanzar el servidor HTTP
//-- ¡Que empiecen los juegos de los WebSockets!
server.listen(PUERTO);
console.log("Escuchando en puerto: " + PUERTO);
```


Se configuran el largo y el ancho de la ventana principal de la aplicación. Se le dan permisos a la aplicación.
``` node
console.log("Arrancando electron...");
//-- Punto de entrada. En cuanto electron está listo,
//-- ejecuta esta función
electron.app.on('ready', () => {
    console.log("Evento Ready!");

    //-- Crear la ventana principal de nuestra aplicación
    win = new electron.BrowserWindow({
        width: 1000,   //-- Anchura 
        height: 850,  //-- Altura

        //-- Permitir que la ventana tenga ACCESO AL SISTEMA
        webPreferences: {
          nodeIntegration: true,
          contextIsolation: false
        }
    });
```
Se configura el archivo html que tiene que abrirse cuando inicie la aplicación de electron. 
Se espera a que cargue la aplicación (a veces puede tardar unos segundos). 
```node
  //-- Cargar interfaz gráfica en HTML
  win.loadFile("chat_electron.html");

  //-- Esperar a que la página se cargue y se muestre
  win.on('ready-to-show', () => {
    win.webContents.send('ip', 'http://' + ip.address() + ':' + PUERTO);
  });
});

electron.ipcMain.handle('test', (event, msg) => {
  io.send(msg);
  win.webContents.send('msg', msg);
});
```

En cuanto al archivo ***index.js***, primero se recuperan los elementos del html:
```node
const btn_test = document.getElementById("btn_test");
const display = document.getElementById("display");
const info1 = document.getElementById("info1");
const info2 = document.getElementById("info2");
const info3 = document.getElementById("info3");
const info4 = document.getElementById("info4");
const info5 = document.getElementById("info5");
const info6 = document.getElementById("info6");
const print = document.getElementById("print");
const usuarios = document.getElementById("users");
const ip_dir = document.getElementById("ip_dir");
const qr = document.getElementById("qr");
```
Se accede a la API de node para extraer la informaciín de arquitectura del sistema, plataforma, versiones...
```node
info1.textContent = process.arch;
info2.textContent = process.platform;
info3.textContent = process.cwd();
info4.textContent = process.versions.node;
info5.textContent = process.versions.chrome;
info6.textContent = process.versions.electron;
});
```
Mandamos a electron los datos que queremos que imprima. En este caso el número de clientes conectados al chat.
```node
electron.ipcRenderer.on('users', (event, message) => {
    console.log("Recibido: " + message);
    usuarios.textContent = message;
});
```
Si se pulsa el botón, aparentemente en electron no ocurre nada, pero se manda un mensaje a los clientes conectados, que verán en el chat web.
```node
btn_test.onclick = () => {
    console.log("Botón apretado!");
    electron.ipcRenderer.invoke('test', "Testing app: Patronus inbox");
}
```
Imprimimos los mensajes de los clientes en el display de la aplicación.
```node
electron.ipcRenderer.on('msg_client', (event, message) => {
    display.innerHTML += message + "<br>";
    display.scrollTop = message.scrollHeight;
});
```
Imprimimos los mensajes recibidos del main.
```node
electron.ipcRenderer.on('print', (event, message) => {
    console.log("Recibido: " + message);
    print.textContent = message;   
  });
```
Por último imprimimos la url donde está el chat, y un código qr para acceder al chat web escaneando dicho qr.
```node
  electron.ipcRenderer.on('ip', (event, message) => {
    console.log("Recibido: " + message);
    ip_dir.textContent = message;
        
        qrcode.toDataURL(message, function (err, url) {
            console.log("Imprimiendo codigo qr");
            qr.src = url;
        });
});
```
Y en el archivo ***index.js*** eso sería suficiente. 
# Manual de usuario
Sabemos que estas deseando chatear con otros potterheads y ver como ha quedado la app de electron, pero primero hay unos pasos a seguir:

1. Lo primero que tienes que hacer para empezar a chatear es descargar la carpeta chat de mi repo: 

     *  Como siempre te dejo el [enlace](https://minhaskamal.github.io/DownGit/#/home?url=https://github.com/Elenadr/2020-2021-LTAW-Practicas/tree/main/P4/Homechat)  a la carpeta que contiene los archivos necesarios para que funcione todo correcto.

     * Si esta opción no funcionara...
Dentro de mi repositorio en la [P4](https://github.com/Elenadr/2020-2021-LTAW-Practicas/tree/main/P4) tendrás que descargarte toda la carpeta aunque solo necesitamos la carpeta Homechat, las demás puedes borrarlas.
2. Una vez que tengas la carpeta descargada, hay que descomprimir. Después, abre un terminal, y metete en el path de la carpeta Homechat.  
Una vez en el path, ejecuta para que se instalen todos los paquetes npm necesarios para el correcto funcionamiento de esta práctica, y después la línea para que se lance la app.
>npm install  

>npm start


3. Y Voilá! Tenemos nuestra aplicación en marcha.  

![](https://raw.githubusercontent.com/Elenadr/2020-2021-LTAW-Practicas/main/P4/wiki/arranque.gif)

4. Y por acá un gif del funcionamiento general. Una vez arranada la app, desde el navegador se pueden abrir todas las pestañas de chat que quieras.  

![](https://raw.githubusercontent.com/Elenadr/2020-2021-LTAW-Practicas/main/P4/wiki/funcionamin.gif)  


5. Te dejo por aquí un pantallazo de la app con una conversación entre potterheads y su habitual rivalidad de casas...


![](https://raw.githubusercontent.com/Elenadr/2020-2021-LTAW-Practicas/main/P4/wiki/chat.png) 



Esto es todo en cuánto a funcionamiento. ¡Espero que te guste la app! ¡Vuelve cuando quieras, encantados de chatear!
Hasta entonces...
Travesura realizada.

# Mejoras
Se han implementado ciertas mejoras en la realización de esta práctica, algunas visibles y otras no tanto.
## Front
Se le ha dado un estilo personalizado con la temática que ya es habitual en mi github. 
After all this exams? 
ALWAYS.

## Back
En la parte del back, en cuando a información se da más información de la requerida, además se proporciona un código qr con el módulo de npm qrcode, para poder escanearlo y acceder al chat web. Aquí un gif de como he accedido al chat usando el qr con mi móvil, además de un pantallazo de la app de electron donde se ve el mismo user, y se recibe el hola.  
 

![](https://github.com/Elenadr/2020-2021-LTAW-Practicas/blob/main/P4/wiki/movil.gif)  

![](https://github.com/Elenadr/2020-2021-LTAW-Practicas/blob/main/P4/wiki/movilpc.png)

Otra mejora ha sido empaquetar la app para mi SO, es decir para MAC, he dejado preparado el package.son para que con un par de comandos puedas empaquetarlo en tu sistema, ya que con lo que pesa no es viable subir a github la app empaquetada.
Si ejecutas estos dos comandos en el path homechat en tu terminal ¡ya estaría listo! ¡aplicación empaquetada!
```node
npm i electron-builder --save-dev 
npm run dist
```
Se creara en el directorio una carpeta dist como esta...  

![](https://github.com/Elenadr/2020-2021-LTAW-Practicas/blob/main/P4/wiki/dist.png)  

Dentro de la carpeta dist, mi programa empaquetado. Como estoy en un Mac se ha creado el .dmg , las aplicaciones que se instalan en mac, tienen esta extensión. Asi que ejecutando el dmg en mi portatil, se me instala la app de electron que he llamado my-magic-chat.  

![](https://github.com/Elenadr/2020-2021-LTAW-Practicas/blob/main/P4/wiki/dmg.png)

Hasta aquí la aventura de LTAW, una pena no haber tenido más tiempo ya que la he disfrutado muchísimo, aunque también la he sufrido. Pronto más y mejor, el back y el front para Hermione no acaban aquí.

# Autor
* [Elena María del Río](https://github.com/Elenadr)
# Licencia
<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Licencia de Creative Commons" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/80x15.png" /></a><br />Este obra está bajo una <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">licencia de Creative Commons Reconocimiento-CompartirIgual 4.0 Internacional</a>.  


