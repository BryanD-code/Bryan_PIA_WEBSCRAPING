# En este proyecto sacare noticias para luego construir un dataset y entrenar modelos que me ayuden a buscar noticias importantes de un activo en concreto 
### En este caso He estraido las noticias para correlacionar con el Nasdaq 100 que es un indice de las 100 empresas tegnologicas mas importantes de EEUU. 
### A partir de los datos optenidos voy a entrenar un modelo que segun las noticias me pueda predecir el pct_change que es el porcentaje de cambio del precio. 
### empezare sacando el pct_change diario del precio

### La idea principal es clasificar las noticias en buenas para el nasdaq o malas:
    - Con un modelo de regresión logistica para intentar clasificar las noticias entre buena o mala
    - Medir la correlación para intentar aplicar un modelo de regrision lineal multivariable para predecir si sube o baja el pct_change. 
    