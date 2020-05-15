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
      <p>Pug is a terse and simple templating language with a strong focus on performance and powerful features.</p>
    </div>
  </body>
</html>
```


