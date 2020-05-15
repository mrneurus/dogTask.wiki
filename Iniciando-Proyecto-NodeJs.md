# Iniciando NodeJs
Antes de comenzar debemos instalar NodeJs, para ello desde la terminal de comandos ejecutamos : 

```
# Using Ubuntu
curl -sL https://deb.nodesource.com/setup_13.x | sudo -E bash -
sudo apt-get install -y nodejs

# Using Debian, as root( e ejecuta como root)
curl -sL https://deb.nodesource.com/setup_13.x | bash -
apt-get install -y nodejs
```
>Estos comandos son para Linux en distros basadas en Debian.Para demas distros o SO visitar la siguiente documentacion  oficial:  [intalar node por consola(package-manager)](https://nodejs.org/en/download/package-manager/)


Comando de inicio : 
Para comenzar un proyecto primero debemos ejecutar en consola la ruta del mismo, y alli correr el comando **npm init** el cual nos mostrara de forma interactiva la configuracion del package.json de nuestra app.
La manera mas sencilla puede ser correr el folder raiz de nuestro proyecto desde VsCode y desde alli ejecutar la Terminal integrada.



Ejecutar: 

`npm init`

Se desplegara en la consola la configuracion interactiva de un archivo package.json, donde vivira nuestra configuracion.

Ejemplo : :

```json
{
  "name": "dogtask",
  "version": "1.0.0",
  "description": "App de Tareas en NodeJs",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "repository": {
    "type": "git",
    "url": "git+https://github.com/mrneurus/dogTask.git"
  },
  "keywords": [
    "task",
    "nodeJs",
    "pug",
    "express"
  ],
  "author": "mrneurus",
  "license": "MIT",
  "bugs": {
    "url": "https://github.com/mrneurus/dogTask/issues"
  },
  "homepage": "https://github.com/mrneurus/dogTask#readme"
}

```

### Instalar Express

Una vez iniciacio el proyecto es necesario comenzar a instalar nuestras dependencias, para ello comenzamos con express.
En node para instalar cosas usamos el gestor de paquetes [npm](https://www.npmjs.com/).


Comando a Ejecutar : 

 `npm i --save express`
> Nota: se puede correr como `npm install` o `npm i` . Notese que se establece la bandera --save, eso siginifica que la dependecia es necesaria para todo el proyecto .Existen depencias que solo se deben ejecutar en el entorno de desarollo, tales como **nodemon**, en esos casos se corre el comando de la siguiente forma: 
`npm i --save-dev <name-depencia>`


Una vez ejecutado tendremos en nuestro *scaffolding* una nueva carpeta : node_modules.

### Instalar Nodemon
Esta depencia nos sirve para que nuestra app este todo el tiempo a la escucha , evitando que al momento de correr cambios tngamos que reiniciar la misma

Comando a Ejecutar : 

`npm i --save-dev nodemon`

### Creando el Servidor Express
Una vez instalado las primeras dependencias debemos crear nuestro servicio de Express para ello en la raiz de nuestro proyecto cremos un archivo .js, en nuestro ejemplo usaremos index.js: 

dentro del index podemos crear y probar nuestro servicio: 

```js
const express = require('express'); 
const app = express();

app.listen(3000);

```

### Ejecutar el servidor 
Para poder correr node y nuestra app, es necesario indicarle en el package.json el comando de arranque .
En el json debemos pasarle el "start": " comando de arranque".En nuestro caso al tener nodemon , nestro comando de arranque será : 
`npm run start` y su configuracion sera asi : 

```json
"start" : "nodemon ./index.js "
```

Quedando nuestro package.json asi : 

```json
{
  "name": "dogtask",
  "version": "1.0.0",
  "description": "App de Tareas en NodeJs",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "start": "nodemon ./index.js"
  },
  "repository": {
    "type": "git",
    "url": "git+https://github.com/mrneurus/dogTask.git"
  },
  "keywords": [
    "task",
    "nodeJs",
    "pug",
    "express"
  ],
  "author": "mrneurus",
  "license": "MIT",
  "bugs": {
    "url": "https://github.com/mrneurus/dogTask/issues"
  },
  "homepage": "https://github.com/mrneurus/dogTask#readme"
}
```
Ya en nuestra consola , y dentro de nustro proyecto, ejecutamos el siguiente comando 

`npm run start` o simplemente `npm start`

Obtendremos por consola el siguiente mensaje : 

```
[nodemon] 2.0.4
[nodemon] to restart at any time, enter `rs`
[nodemon] watching path(s): *.*
[nodemon] watching extensions: js,mjs,json
[nodemon] starting `node ./index.js`
```
Con esto, podemos ir a nuestro, poniendo el puerto defnido en el index.js  [localhost:4000](http://localhost:4000)
> obtendremos en el navegador un Cannot GET /.Esto se debe a que no definimos rutas aun para que nuestro servidor devuelva por pantalla la peticion del cliente.

Para ello, ahora crearemos una ruta sencilla para el home . Esto por el momento lo haremos en el index.js, pero en el partado de [rutas](https://github.com/mrneurus/dogTask/wiki/Rutas(routes)), se amplia sobre el tema.

```js
const express = require('express'); 
const app = express();

// agregamos una ruta 

app.use('/',(req, res) ) => {
     res.send("soy el home");
});

app.listen(3000);
```











