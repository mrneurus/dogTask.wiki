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















