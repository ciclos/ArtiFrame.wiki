# Clases principales para mover las imagenes:
## Tenemos un articulo (cabecera, cuerpo, imagen), lo cual mediante las clases del articulo podemos mover la imagen a la derecha o a la izquierda
**img_izquierda** = sirve para colocar la imagen a la izquierda y el contenido y el titulo a la derecha

```html
<article class="**img__izquierda**">
     <header>Titulo Articulo</header>
     <p>Contenido del articulo</p>
      <img src="../img/img.png" alt="">
</article>
```
**img_derecha** = sirve para colocar la imagen a la derecha y el contenido y el titulo a la izquierda
```html
<article class="**img__derecha**">
    <header>Titulo Articulo</header>
     <p>Contenido del articulo</p>
      <img src="../img/img.png" alt="">
</article>
```
# Clases principales para mover el texto del contenido (centrado, derecha, izquierda)
 ```html
 <article class="img__izquierda">
          <header class="**centrado**">Titulo Articulo</header>
         <p class="**derecha**">Contenido del articulo</p>
        <img src="../img/img.png" alt="">
</article>
```


 