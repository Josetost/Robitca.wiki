# Navegación Global: GPP
El objetivo de esta práctica es navegar a través de una navegación global y el uso de un gradiente y obtener la ruta mas corta.

 
## Gradiente
Para calcular el gradiente primeramente señalamos el punto de destino y a partir de ahí expandimos el gradiente de tal manera que cada celdilla mas alejada del punto de destino la pinta de un color mas claro, quedando al final el punto de destino negro y el punto mas alejado blanco. Esto lo hacemos para posteriormente poder navegar con el robot hacia el destino señalado. Además hay que tener en cuenta los muros que tenemos, en estas zonas no vamos a expandir el gradiente.

## Navegación
Para la navegación lo que hacemos es explorar en un radio X del robot el punto con menor coste, una vez obtenido este punto el robot se dirigirá hacia este con el uso de la función atan, que nos ayuda para calcular la orientación de nuestro robot, y una velocidad constante. Este proceso se repite indefinidamente hasta que nuestro robot este dentro de un rango cercano a nuestro destino.


[Video de muestra de la ejecucion.](https://user-images.githubusercontent.com/73531592/208153838-0bee13f4-2b5b-40dc-aa7d-bd0ec6dfebef.mp4)

