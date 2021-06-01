![](https://raw.githubusercontent.com/Elenadr/2020-2021-LTAW-Practicas/main/P2/wiki/p2.png)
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
En cuanto al front, se ha llevado a cabo con las herramientas aprendidas en CSAI, se han creado varias páginas html, con sus correspondientes documentos de estilo en css. Importante observar el fondo de la web, que está en movimiento, se ha realizado con ayuda de Javascript.  
Todas las imágenes necesarias para la visualización se encuentran en la carpeta [wiki](https://github.com/Elenadr/2020-2021-LTAW-Practicas/tree/main/P2/wiki) de la P2, subidas a github, no es necesario descargarlas.

## Back-end
En lo que se refiere al back, para programar el servidor web se ha utilizado nodejs. 
Se parece a la P1, solo que esta tienda nos brinda páginas dinámicas. Tenemos identificación con login, carrito de la compra procesmiento de compra... Todo ello implementado con javascript utilizando formularios, peticiones ajax, y Json.
Primero se requieren los módulos necesarios.
```node
//Modulos node
const http = require('http');
const fs = require('fs');
const url = require('url');
```
Después leemos con fs cada html y lo convertimos ne constante para usarlo más cómodo.
```node
//Constantes
const PUERTO = 9000;

const MAIN = fs.readFileSync('pages/main.html','utf-8');
const FAIL = fs.readFileSync('pages/fail.html','utf-8');
const HARRY = fs.readFileSync('pages/harry_v.html','utf-8');
const HERMIONE = fs.readFileSync('pages/hermione_v.html','utf-8');
const DUMBLEDORE = fs.readFileSync('pages/dumbledore_v.html','utf-8');
const SIRIUS = fs.readFileSync('pages/sirius_v.html','utf-8');
const VOLDEMORT = fs.readFileSync('pages/voldemort_v.html','utf-8');
const RON = fs.readFileSync('pages/ron_v.html','utf-8');
const FORMULARIO = fs.readFileSync('pages/formulario.html','utf-8');
const RESPUESTA = fs.readFileSync('pages/respuesta.html','utf-8');
const FORMERROR = fs.readFileSync('pages/form_error.html','utf-8');
const LOGOUT = fs.readFileSync('pages/logout.html','utf-8');
const CART = fs.readFileSync('pages/cart.html','utf-8');
const FIN =fs.readFileSync('pages/fin.html','utf-8');

const PEDIDO = fs.readFileSync('pages/pedido.html', 'utf-8');
const FICHJSON ='tienda.json';
//-- Leer el fichero JSON
const  tienda_json = fs.readFileSync(FICHJSON);
//-- Crear la estructura tienda a partir del contenido del fichero
const tienda = JSON.parse(tienda_json);
```
Leemos los productos y sus atributos del fichero json.
```node
//-- Leer el fichero JSON
const  tienda_json = fs.readFileSync(FICHJSON);
//-- Crear la estructura tienda a partir del contenido del fichero
const tienda = JSON.parse(tienda_json);
let productos_disp = [];
let product_list = [];
let shopcart = "";
tienda[0]["productos"].forEach((element, index)=>{
  console.log("Producto " + (index + 1) + ": " + element.nombre +
              ", Stock: " + element.stock + ", Precio: " + element.precio);
  productos_disp.push([element.nombre, element.descripcion, element.stock, 
                      element.precio]);
  product_list.push(element.nombre);
});
let busqueda = "";
```
Se define constante mime para poder manejar, css,json, iamgenes...
```node
const mime = {
  'html' : 'text/html',
  'css'  : 'text/css',
  'jpg'  : 'image/jpg',
  'ico'  : 'image/x-icon',
  'js'   : 'application/javascript',
  'json' : 'application/json'
};
```

Función para asignar la cookie del usuario, la función para el carro es igual, por no repetir código no la copio aquí.
```node
function get_user(req) {

  //-- Leer la Cookie recibida
  const cookie = req.headers.cookie;

  //-- Hay cookie
  if (cookie) {
    
    //-- Obtener un array con todos los pares nombre-valor
    let pares = cookie.split(";");
    
    //-- Variable para guardar el usuario
    let user;

    //-- Recorrer todos los pares nombre-valor
    pares.forEach((element, index) => {

      //-- Obtener los nombres y valores por separado
      let [nombre, valor] = element.split('=');

      //-- Leer el usuario
      //-- Solo si el nombre es 'user'
      if (nombre.trim() === 'user') {
        user = valor;
      }
    });

    //-- Si la variable user no está asignada
    //-- se devuelve null
    return user || null;
  }
}
```
Se crea el server, esto ya se comento en la P1, y pueden verse los comentarios.
```node
const server = http.createServer((req, res)=>{
  //-- Leer la Cookie recibida y mostrarla en la consola


  console.log("Petición recibida!");
    //-- Construir el objeto url con la url de la solicitud
    const myURL = new URL(req.url, 'http://' + req.headers['host']);
      //-- Leer los parámetros
    console.log("");
    console.log("Método: " + req.method);
    console.log("Recurso: " + req.url);
    console.log("  Ruta: " + myURL.pathname);
    console.log("  Parametros: " + myURL.searchParams);  
    const login ='Login';
    //-- Por defecto entregar main
    let content_type = mime["html"];
    let content = MAIN.replace("HTML_EXTRA", `<i class="fas fa-user"></i>`+ login + "</p>");
    let productos = "";
    //-- Obtener le usuario que ha accedido
    //-- null si no se ha reconocido
```
Para leer nombre y password de usuario y verlo ne terminal, 
```node
let nombre = myURL.searchParams.get('nombre');
    let pwd = myURL.searchParams.get('pwd');
    console.log(" Nombre usuario: " + nombre);
    console.log(" Password: " + pwd); 
  //-- Obtener le usuario que ha accedido
  //-- null si no se ha reconocido
  let user = get_user(req);
  console.log("User: " + user);
```
Por último un gran if-else, donde se comprueba la url, y según la que sea, se entrega lo solicitado.
Por ejemplo cuando se pide formulario, se comprueba si son correctos, cuando se escribe en el cuadro de búsqueda se compara con el json. Cuando se añade al carro se asigna cookie...
```node
if(myURL.pathname == '/' ){
      //--- Si la variable user está asignada
      if (user) {

        //-- Añadir a la página el nombre del usuario
        console.log("user: " + user);
        content = MAIN.replace("HTML_EXTRA", `<i class="fas fa-user-check"></i>` + user + "</p>");
      } else {
        //-- Mostrar el enlace a la página de login
        content = MAIN.replace("HTML_EXTRA", `<i class="fas fa-user"></i>`+ login + "</p>");
      }

    }else if(myURL.pathname == '/harry_v'){
  
      content=HARRY;
    }else if(myURL.pathname == '/hermione_v'){
      content=HERMIONE;
    }else if(myURL.pathname == '/dumbledore_v'){
      content=DUMBLEDORE;
    }else if(myURL.pathname == '/sirius_v'){
      content=SIRIUS;
    }else if(myURL.pathname == '/ron_v'){
      content=RON;
    }else if(myURL.pathname == '/voldemort_v'){
      content=VOLDEMORT;

    }else if(myURL.pathname == 'harry_v/cart'){

      console.log('harry');
    }else if(myURL.pathname == '/formulario.html'){
      if(user){
        content = LOGOUT;
        console.log('Ya estamos log');
      }else{
        content = FORMULARIO;
      }
    }else if(myURL.pathname == '/buscar'){
      tienda[0]["productos"].forEach((element, index)=>{
        console.log("Producto " + (index + 1) + ": " + element.nombre +
                    ", Stock: " + element.stock + ", Precio: " + element.precio 
                    + ", Descripcion: " + element.descripcion);
        productos_disp.push([element.nombre, element.descripcion, element.stock, 
                             element.precio, element.descripcion]);
        product_list.push(element.nombre);
      });
      console.log();
    }else if(myURL.pathname == '/procesar'){

      content_type = "text/html";

      let html_extra = "";
      
      if (nombre=="Hermione" & pwd == "1234"){
        html_extra = "<h2>Welcome back Hermione</h2>";
        res.setHeader('Set-Cookie', "user="+ nombre);
        content = RESPUESTA.replace("HTML_EXTRA", html_extra);
      }else if(nombre=="Voldemort" & pwd == "6789")  {
         html_extra = "<h2>Welcome back  who shall not be named </h2>";
         res.setHeader('Set-Cookie', "user="+ nombre);
         content = RESPUESTA.replace("HTML_EXTRA", html_extra);
      }else{
        content=FORMERROR;

      }
  
    }else if(myURL.pathname == '/cart_harry'){
      content = HARRY;
      if(user==null){
        content = FORMULARIO; 
      }else{
        if (shopcart == "") {
          shopcart = "cart=harrys-wand";
          res.setHeader('Set-Cookie', shopcart);
        }else{
          shopcart = shopcart + ",harrys-wand";
          res.setHeader('Set-Cookie', shopcart);
        }
      }

    }else if(myURL.pathname == '/cart_hermione'){
      content = HERMIONE;
      if(user==null){
        content = FORMULARIO; 
      }else{
        if (shopcart == "") {
          shopcart = "cart=hermiones-wand";
          res.setHeader('Set-Cookie', shopcart);
        }else{
          shopcart = shopcart + ",hermiones-wand";
          res.setHeader('Set-Cookie', shopcart);
        }
      }
    }else if(myURL.pathname == '/cart_dumbledore'){
      content = DUMBLEDORE;
      if(user==null){
        content = FORMULARIO; 
      }else{
      if (shopcart == "") {
        shopcart = "cart=dumbledores-wand";
        res.setHeader('Set-Cookie', shopcart);
      }else{
        shopcart = shopcart + ",dumbledores-wand";
        res.setHeader('Set-Cookie', shopcart);
      }
    }
    }else if(myURL.pathname == '/cart_voldemort'){
      content = VOLDEMORT;
      if(user==null){
        content = FORMULARIO; 
      }else{
        if (shopcart == "") {
          shopcart = "cart=voldemorts-wand";
          res.setHeader('Set-Cookie', shopcart);
        }else{
          shopcart = shopcart + ",voldemorts-wand";
          res.setHeader('Set-Cookie', shopcart);
        }
      }
    }else if(myURL.pathname == '/cart_sirius'){
      content = SIRIUS;
      if(user==null){
        content = FORMULARIO; 
      }else{
        if (shopcart == "") {
          shopcart = "cart=sirius-wand";
          res.setHeader('Set-Cookie', shopcart);
        }else{
          shopcart = shopcart + ",sirius-wand";
          res.setHeader('Set-Cookie', shopcart);
        }
      }
    }else if(myURL.pathname == '/cart_ron'){
      content = RON;
      if(user==null){
        content = FORMULARIO; 
      }else{
        if (shopcart == "") {
          shopcart = "cart=ronss-wand";
          res.setHeader('Set-Cookie', shopcart);
        }else{
          shopcart = shopcart + ",rons-wand";
          res.setHeader('Set-Cookie', shopcart);
        }
      }
    }else if(myURL.pathname == '/cart.html') {
      content=CART;

    }else if(myURL.pathname == '/pedido'){

      if (user) {
        content=PEDIDO;
        buy = get_cart(req);
        direction = myURL.searchParams.get('direccion');
        card = myURL.searchParams.get('tarjeta');
        pedido = {
          "usuario":user,
          "direccion":direction,
          "tarjeta":card,
          "compra":buy,
          "importe":price
        };
        lista_json = fs.readFileSync("tienda.json");
        lista = JSON.parse(lista_json);
        lista["pedidos"].push(pedido);
        fs.writeFileSync("tienda.json", JSON.stringify(lista));
        pedido["compra"].forEach(element => {
          sold += "- " + element + "<br>";
        });
        change_2 = fs.readFileSync(content, 'utf-8');
      } else {
        content=MAIN;
      }
      
    }else if(myURL.pathname == '/productos'){
          console.log("Peticion de Productos!")
          content_type = mime["json"];

        //-- Leer los parámetros
        let param1 = myURL.searchParams.get('param1');

        //-- Convertimos los caracteres alphanumericos en string
        param1 = param1.toUpperCase();

        console.log("  Param: " +  param1);

        //-- Se construye nuevo Array de resultado de busquedas
        let result = [];

        //-- Para ello
        //-- Recorremos todos los productos de la base de datos
        //-- Y los que cuadren, se añaden al array
        for (let prod of tienda["productos"]) {
            //-- Pasar a mayúsculas
            prodU = prod.toUpperCase();

            //-- Si el producto comienza por lo indicado en el parametro
            //-- meter este producto en el array de resultados
            if (prodU.startsWith(param1)) {
                result.push(prod["nombre"]);
        
            }
        }
        //-- Imprimimos el aray de resultado de busquedas
        console.log(result);
        busqueda = result;
        //-- Pasamos el resultado a formato JSON con stringify
        content = JSON.stringify(result);
        return
    }else if(myURL.pathname == '/search'){
      if (busqueda[0] == 'Harrys Wand') {
        content = HARRY;
        busqueda = "";

      }else if(busqueda[0] == 'Hermiones Wand'){
        content = HERMIONE;
        busqueda = "";
      }else if(busqueda[0] == 'Dumbledores Wand'){

        content = DUMBLEDORE;
        busqueda = "";
      }else if(busqueda[0] == 'Voldemorts Wand'){

        content = VOLDEMORT;
        busqueda = "";
      }else if(busqueda[0] == 'Sirius Wand'){

        content = SIRIUS;
        busqueda = "";
      }else if(busqueda[0] == 'Rons Wand'){

        content = RON;
        busqueda = "";
      }else{
        content = MAIN;
        content = MAIN.replace("HTML_EXTRA", `<i class="fas fa-user-check"></i>` + user + "</p>");
        busqueda = "";
      }
    }else if (myURL.pathname == '/fin'){
      content = FIN;
    }else{
      const objetourl= url.parse(req.url);
      let camino = 'pages'+ objetourl.pathname;
      console.log('Camino ' + camino);
      fs.readFile(camino, (error, contenido) =>{
        if(!error){
          const vec = camino.split('.');
          const extension = vec[vec.length-1];
          const content_type = mime[extension];
          res.setHeader('Content-Type', 'content_type');
          res.write(contenido);
          res.end();
        }else{
          res.writeHead(404,{'Content-Type': content_type});
          res.write(FAIL);
          res.end();
        }
      });
      return;  
    }
    res.setHeader('Content-Type', 'content_type');
    res.write(content);
    res.end;
});
```
El último else es una adaptación para que devuelva los tipos mime de la P1.
Por último se lanza server
```server.listen(PUERTO);```


# Manual de usuario
Sabemos que estas deseando ver nuestras ofertas, pero primero hay unos pasos a seguir:

1. Lo primero que tienes que hacer para disfrutar es descargar los archivos para ello tenemos dos opciones: 

     *  La primera es la más sencilla, te he preparado un [enlace](https://minhaskamal.github.io/DownGit/#/home?url=https://github.com/Elenadr/2020-2021-LTAW-Practicas/tree/main/P2/Tienda) para que te sea más cómodo y no tengas que perderte demasiado en mi repositorio. 

     * Si esta opción no funcionara...  te dejo el camino tedioso pero igualmente funcional.
Dentro de mi repositorio en la [P2](https://github.com/Elenadr/2020-2021-LTAW-Practicas/tree/main/P2) tendrás que descargarte toda la carpeta aunque solo necesitamos la carpeta Tienda, las demás puedes borrarlas.
2. Una vez que tengas la carpeta descargada, hay que descomprimirla. Ahora, abre un terminal, y metete en el path de la carpeta tienda una vez allí ejecuta el server. 
> node tienda.js
4. Ahora viene lo divertido, abre un navegador, preferiblemente Mozilla Firefox, y escribe lo siguiente:  
> 127.0.0.1:9000/
5. ¡Tachaaaan! Bienvenido a Ollivander's, ¡La varita escoge al mago! 

![](https://github.com/Elenadr/2020-2021-LTAW-Practicas/blob/main/P1/wiki/main.png?raw=true)  

Investiga tocando todos los botones que se te ocurran y ver a donde te llevan. 
Un gif para que veas como va.
![](https://raw.githubusercontent.com/Elenadr/2020-2021-LTAW-Practicas/main/P2/wiki/general.gif)
¡Esperamos que disfrutes mucha nuestra tienda! 
¡Entra cuando quieras!
Hasta entonces...
Travesura realizada.

# Mejoras
Se han implementado ciertas mejoras en la realización de esta práctica, algunas visibles y otras no tanto.
## Front
En la parte del front se han diseñado más producto. Se ha hecho una simplificación de la P1, por falta de tiempo.


## Back
En la parte del back, el usuario se tiene que identificar con nombre y password.

![](https://raw.githubusercontent.com/Elenadr/2020-2021-LTAW-Practicas/main/P1/wiki/recurso_invalido.gif)  



Hasta aquí la aventura 2, nos seguimos leyendo en próximos capítulos.
Debido al poco tiempo en este cuatrimestre soy plenamente consciente que aunque he implementado todos los mecanismos requeridos, no funcionan como deberían, y la verdad es que me pesa porque le he dedicado muchas horas y cariño a la asignatura pero no he dado más de mí. 
He intentado explicarlo todo lo mejor que he podido. Y con lo cabezona que soy aunque apruebe la asignatura, voy a pegarme con la práctica para que todos los mecanismos funcionen correctamente.  

# Autor
* [Elena María del Río](https://github.com/Elenadr)
# Licencia
<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Licencia de Creative Commons" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/80x15.png" /></a><br />Este obra está bajo una <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">licencia de Creative Commons Reconocimiento-CompartirIgual 4.0 Internacional</a>. 