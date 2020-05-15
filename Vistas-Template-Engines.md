# Nuestras Vistas

Para crear nuestras vistas , vamos a hacer uso de los motores de plantilla, o mejor conocidos como los [Template Engines](https://expressjs.com/en/resources/template-engines.html).
Como habras notado en el Link, tenemos una lista bastante grande de Templates Engines. ¿Pero que vamos hacer con ellos ?
Los T.E nos permiten crear nuestro frontend, no son mas que procesadores de HTML que podemos usar en una aplicacion con Express.Los TE, nos permite acceder a los datos expuestos por el modelo y renderizarlo en el navegador.

## Intalar un Template Engine.
Para poder usar un TE, en nuestro proyecto debemos correr el siguiente comando :

Ejemplo con  [pug](https://github.com/pugjs/pug) : : 
<img src="https://camo.githubusercontent.com/a43de8ca816e78b1c2666f7696f449b2eeddbeca/68747470733a2f2f63646e2e7261776769742e636f6d2f7075676a732f7075672d6c6f676f2f656563343336636565386664396431373236643738333963626539396431663639343639326330632f5356472f7075672d66696e616c2d6c6f676f2d5f2d636f6c6f75722d3132382e737667" data-canonical-src="https://cdn.rawgit.com/pugjs/pug-logo/eec436cee8fd9d1726d7839cbe99d1f694692c0c/SVG/pug-final-logo-_-colour-128.svg" style="max-width:100%;" height="200" align="right">

`npm install --save pug`|

### Ejemplo de sintaxis de Pug : 

```pug
doctype html
html(lang="en")
  head
    title= pageTitle
    script(type='text/javascript').
      if (foo) bar(1 + 5)
  body
    h1 Pug - node template engine
    #container.col
      if youAreUsingPug
        p You are amazing
      else
        p Get on it!
      p.
        Pug is a terse and simple templating language with a
        strong focus on performance and powerful features.

```

Lo que renderiza : 

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <title>Pug</title>
    <script type="text/javascript">
      if (foo) bar(1 + 5)
    </script>
  </head>
  <body>
    <h1>Pug - node template engine</h1>
    <div id="container" class="col">
      <p>You are amazing</p>
      <p>Pug is a terse and simple templating language with a
       strong focus on performance and powerful features.</p>
    </div>
  </body>
</html>
```
### Usando Pug ::
Primero instalamos pug en nuestro proyecto, para esto antes es necesario detener el servidor .

Ejecutamos : 
`npm i --save pug`

Ahora reiniciamos el servidor con nuestro `npm start`

Una vez que contemos con pug instalado, podemos crear nuestra carpeta de vistas, por convencion vamos a llamarla "views".

### Habilitando el path y pug en nuestro proyecto :: 

Primero en nuestro index.js principal, debemos llamar al path, el cual nos dara la posibilidad de acceder a los filieSystem de nuestro proyecto para elllo agragamos : 



```js
const express = require ('express');
const routes = require('./routes')
const path = require('path')//nos permite acceder al filesystem del proyecto

const app = express();

// agregamos una ruta 
app.use('/', routes() )

app.listen(4000);
```
Luego hablitamos el template engine y agregamos la ruta de las vistas con el siguiente codigo:

```js
app.set('view engine','pug')
app.set('views',path.join(__dirname,'./views'))
 ```
Completo quedaria asi nuesto index.js principal

```js
const express = require ('express');
const routes = require('./routes')
const path = require('path')//nos permite acceder al filesystem del proyecto

const app = express();
// habilitamos nuestro TEMPLATE ENGINE
app.set('view engine','pug')
// agregamos la ruta de las vistas
app.set('views',path.join(__dirname,'./views'))
// agregamos una ruta 
app.use('/', routes() )

app.listen(4000);
```
## Nuestra primer pagina con PUG.

Como vimos , el MVC, responde a lo siguiente, desde la vista lanzamos una peticion, en nuestro caso llamamos a una pagina , ya sea el home(/), o paginas internas(/about;/contacto), esas mismas estan definidas por el router, este se comunica con el controlador(controller) y le avisa que esta pasando algo, en este caso un get a una pagina(endpoints), el controller entonces se fija que tiene para ese get, y entonces devuelve un res.send(....). 
Hasta el momento todos nuestros endponit devolvian de forma "harkcodeada" un response, entonces ahora que tenemos PUG podemos devolver **HTML**, Vamos por ello :+1: 




### Primero , nuestro index.pug: 
Para mostrar un archivo usando PUG, tenemos que crear en la carpeta de Views, un archivo con extenxion .pug, en mi caso lo voy a llamar perro.pug.
Dentro del mismo voy a usar la sintaxis de PUG , y creare un h1 y una img : 

```pug
body
    h1(style="text-align:center") Soy un perro desde pug.
    img(src=("https://camo.githubusercontent.com/a43de8ca816e78b1c2666f7696f449b2eeddbeca/68747470733a2f2f63646e2e7261776769742e636f6d2f7075676a732f7075672d6c6f676f2f656563343336636565386664396431373236643738333963626539396431663639343639326330632f5356472f7075672d66696e616c2d6c6f676f2d5f2d636f6c6f75722d3132382e737667") width='200px' style="left:50%;position:relative;transform:translateX(-50%)" )



```







### Segundo , el controlador : 
Vamos a crear en controllerProyecto.js, el export de nuestro get.

```js
exports.proyectosPug = (req,res)=>{
    res.render('index')
}

```
ahora deberia estas asi : 

 ```js
exports.proyectosHome = (req,res)=>{
    res.send('home desde el controller')
}

exports.proyectosAbout = (req,res)=>{
    res.send('About desde el controller')
}

exports.proyectosContacto = (req,res)=>{
    res.send('Contacto desde el controller')
}
// export para el index de PUG
exports.proyectosPug = (req,res)=>{
    res.render('index')
}

 ```







