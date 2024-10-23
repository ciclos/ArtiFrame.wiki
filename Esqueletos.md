# Esqueletos
En artiframe, tenemos los esqueletos, los cuales definen la estructura de la pagina, es decir mediante las clases del body podremos especificar si tendremos un nav vertical horizontal, si las secciones del main serán filas o en columnas, si contendrá un aside

## Menú navegación
Para nuestra navegación tendremos dos tipos de navegación, horizontal y vertical, siempre deberemos especificar el tipo de navegacion 
### Menú horizontal
```html
<body class="simple simple--navHorizontal">
```
### Menú vertical
```html
<body class="simple simple--navVertical">
```
## Aside
Tendremos que especificar si el aside existirá en nuestra pagina, dado que si tenemos el menú vertical no deberemos tener un aside
Especificar aside:
```html
<body class="simple simple--navHorizontal simple__aside">
```
Por defecto se colocara ala izquierda, pero podemos ponerlo a la derecha
```html
<body class="simple simple--navHorizontal simple__aside simple__aside--derecha">
```

## Main
Podremos definir si nuestro main sera por columnas o por filas
```html
<body class="simple simple--navHorizontal simple__main--filas">
```
```html
<body class="simple simple--navHorizontal simple__main--columnas">
```

## Ejemplos
En este ejemplo tenemos un nav horizontal con un main distribuido en filas y un aside en la derecha
```html
<body class="simple simple--navHorizontal simple__main--filas simple__aside simple__aside--derecha">
```

![esqueletos](https://github.com/user-attachments/assets/0ff900a4-8e98-4875-ae27-09e05d761024)
