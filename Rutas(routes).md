# Rutas en NodeJs

En nuestro inicio de de app, ejecutamos en el index.js , el siguiente codigo para poder tener una respuesta en el navegador : 

```js
// agregamos una ruta 
app.use('/',(req, res) ) => {
     res.send("soy el home");
});
```
En el codigo usas el .use, esto es una funcion que captura cualqueir request de http(get,post,update), realiza un respuesta.
Tambien usasmos el .send como respuesta a la peticion. Basicamente esto lo que hace es enviar la respuesta.

Los tipos de res que podemos ejecutar son send, get,post,json.

## Creando las rutas

Al momento de crear una app con rutas , la mejor practica es crear en un directorio routes la responsabilidad de la creacion de las rutas , y no hacerlo en el index.js
Entonces debemos crear una carpeta em el scaffoldind de nuestro proyecto el folder "routes".
Dentro del mismo crearemos un nuevo archivo js, nosotros lo llamaremos index.js , tambien.

Para definir las rutas debemos tener el siguiente codigo.Nos haremos del uso de exprees routers:

```js
const express = require ('express');
const router = express.Router();

module.exports = function(){
     //ruta
    router.get('/',(req,res) => {
    res.send('Home')      
});

return router;
}

```

Ahora en nuestro index.js principal debemos realizar algunas cambios, debemos traernos las rutas : 


```js
const express = require ('express');
const routes = require('./routes')

const app = express();


// agregamos una ruta 

// aca en vez de poner el req,res, directamente le pasamos la funcion routes() que nos da el require de arriaba.
// con simplemente este llamado, podemos disponer de todas nustras rutas y mostrarlas.
app.use('/', routes() ) 

app.listen(4000);

```
Siquiesieramos tener mas de una page, por ejemplo un **About** o una pagina de **Contacto**, simplemente en nuestro index de rutas las agregamos:

```js
const express = require ('express');
const router = express.Router();

module.exports = function(){
     //ruta del home
    router.get('/',(req,res) => {
    res.send('Home')      
});
    //ruta de un about

    router.get('/About',(req,res) =>{
        res.send('About')
    });

    //ruta de un Contacto
    router.get('/contacto',(req,res) =>{
        res.send('Contacto')
    })

return router;
}

```
Con esto ya disponemos en nuestro [llocalhost:4000](http://localhost:4000) de los endpoints /about y /contacto

* [localhost:4000/about](http://localhost:4000/about)

* [localhost:4000/contacto](http://localhost:4000/contacto)

> Notese que en estos ejemplos nuestro index de ruta , no solo define las mismas , sino que ademas establece la respuestas por cada get o peticion .Esto seria incorrecto de usar, ya que NodeJS nos permite hacernos del Modelo Vsita Controlador, y apreovechar el potencial que tiene la separacion de responsabilidades.
En el apartado ¿De que va el MVC(Model-View -Controller)? , podemos acercarnos a sus caracteristicas y ver como es la separacion de responsabilidades en un proyecto.













