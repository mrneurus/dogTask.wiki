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















