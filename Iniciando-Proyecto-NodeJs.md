# Iniciando NodeJs

Para comenzar un proyecto primero debemos ejecutar en consola la ruta del mismo, y alli correr el comando **npm init** el cual nos mostrara de forma interactiva la configuracion del package.json de nuestra app.
La manera mas sencilla puede ser correr el folder raiz de nuestro proyecto desde VsCode y desde alli ejecutar la Terminal integrada.

Comando de inicio : 

`npm init`

Se desplegara en la consolala configuracion interactiva de un archivo package.json, donde vivira nuestra configuracion.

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













