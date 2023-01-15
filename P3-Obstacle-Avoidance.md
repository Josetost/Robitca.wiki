# NAVEGACIÓN LOCAL CON VFF

## Objetivo
El objetivo de esta practica es que un choche de F1 mediante el algoritmo de VFF vaya recorriendo todos los puntos que hay repartidos a traves de todo el circuito sin salirse de la pista y sin chocarse con ningun obstaculo.

## Resolucion
Para resolver el ejercicio necesitamos hacer uso de VFF y para ello necesitamos los tres vectores de fuerza necesarios, atractivo, repulsivo y resultante.

### Fuerza atractiva
Para calcular la fuerza atractiva simplemente necesitamos obtener las coordenadas de nuestro primer punto, una vez obtenidas es necesario normalizar esta fuerza para que no sea excesivamente grande y se interponga a las demas lo que puede llegar a ocasionar que nuestro coche no esquive los obstaculos y se estrelle.

### Fuerza Repulsiva
La fuerza repulsiva se calcula obteniendo todas las medidas del láser, haciendo la media y luego normalizarla al igual que la anterior para que el número tenga sentido.

### Fuerza Resultante
La fuerza resultante simplemente es calcular la resta de la atractiva menos la repulsiva.

### Seguir las fuerzas
Para seguir las fuerzas que acabamos de calcular se hace uso de la funcion atan2, que nos da una velocidad que usaremos como angular que alinear el coche con el vector resultante y una fuerza lineal constante.

## Resultado

[Video de muestra de la ejecucion.](https://user-images.githubusercontent.com/73531592/203023455-be6cd0fe-bb56-4e02-bf1a-ade56a0a2443.mp4) 


