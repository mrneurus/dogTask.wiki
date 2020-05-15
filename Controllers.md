## Controllers en nuetra app.

Hasta el momento vimos como crear las rutas de nuestra app y como desde ellas se daba un response a la peticion que venia por el navegador.

Ahora debemos segregar esa responsoabilidad, para ello creamos en nuestro proyecto la carpeta de controllers, y denntro de ella creamos un archivo js que tendra el codigo de nuestro primer controlador.
En nuestro caso de ejemplo lo llamaremos "proyectosController.Js":

## El codigo de nuestro Controller : 
```js
exports.proyectosHome = (req,res)=>{
     res.send('home')
}

```
> Notese que hacemos un exports de lo que ahora sera el accionar de proyectosHome, el cual tendra como tarea realizar algo cuando exista un require desde la vista, en este caso mostrar el texto home, mas adelante sera la renderizacion de nuestro contenido.

Ahora en nuestro archivo index de routes(routes/index.js) realizamos  la importacion del controlador y lo llamamos en la funcion de la ruta:

```js
const express = require ('express');
const router = express.Router();

//IMPORTANDO EL CONTROLADOR: 
const proyectoController = require('../controllers/proyectoController')

module.exports = function(){
     //ruta del home usando el controlador
    router.get('/', proyectoController.proyectosHome);
    //ruta de un about

    router.get('/About',(req,res) =>{
        res.send('About')
    });

    //ruta de un about
    router.get('/contacto',(req,res) =>{
        res.send('Contacto')
    })

return router;
}
```
Hagamos lo mismo para las demas rutas y sus peticiones: 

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

```
Ahora lo usamos en la funcion a los dos controllers que creamos : 

```js
const express = require ('express');
const router = express.Router();

//IMPORTANDO EL CONTROLADOR: 
const proyectoController = require('../controllers/proyectoController')

module.exports = function(){
     //ruta del home usando el controlador
    router.get('/', proyectoController.proyectosHome);
    //ruta de un about usando su controlador

    router.get('/About',proyectoController.proyectosAbout);

    //ruta de contacto usando su  controlador.
    router.get('/contacto',proyectoController.proyectosContacto)
return router;
}

```
Con esto,tenemos una idea basica como funciona el controller, ahora el siguiente paso es meternos con las **Vistas**.
 
