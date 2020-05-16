# Master Page

Un mastaer page no es mas que un layout para poder crear los bloques de contenido que se van a repetir en nuestras paginas, (header,nav,footer)
Para ello creamos un archivo en nuestro folder de vista , lo llamaremos layout.pg, y en el debajo del body haremmos un bloque llamado contenido , asi : 

```pug
<!DOCTYPE html>
html(lang="en")
    head
        meta(charset="UTF-8")
        meta(name="viewport", content="width=device-width, initial-scale=1.0")
        title Master-page
    body
        header
            nav NAV
        
        block contenido
```
La marca block nos permite decir de alguna forma que hasta alli todo sera contenido que se podra llamar en otras vistas.

FIjate que tiene un nav, ahhora necesito que la pagina nosotros tenga el mismo nav, para ello escribimos dentro de la vista de nosotros "extends" :+1: 

```pug
extends layout
block contenido
             p Nosotros con reseña y un nav heredado del layout.

```



