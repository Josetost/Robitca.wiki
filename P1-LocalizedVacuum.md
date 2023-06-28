# localizedvacuum

# Objetivo

El objetivo de esta práctica es crear una aspiradora que consigua limpiar de manera sistemática un mapa, para ello hará uso del algoritmo BSA.

## Resolución

Para resolver el ejercicio, necesitamos seguir una serie de pasos:

### Obtención del mapa.

El primer paso que debemos seguir es la obtención del mapa, para ello dentro del repositorio de github de JdeRobots nos encontramos con la imagen de este. Una vez tenemos el mapa debemos de discretizarlo, para ello se asume que el robot tiene un tamaño de 15x15 pixeles, por lo que creamos celdas de este tamaño para todo el mapa, lo que nos dara un 33x33.

Luego de esto, debemos de dilatar y erosionar el mapa para engordar los obstaculos y que el robot no se choque con ellos.

Nos dará algo como esto:

![imagen](https://github.com/Josetost/Robitca/assets/73531592/e9589065-3bbd-44cf-8ed5-01d5d5f27250)

### Creacion del BSA

Para obtener el algoritmo BSA, el cúal en mi caso prioriza las siguientes direcciones en orden: OESTE (izquierda), NORTE (arriba), ESTE (derecha), SUR (abajo), necesitamos saber las celdillas que estan disponibles y las que estan ocupadas para ello se analiza el pixel central de esta.

El pixel si es negro nos inddicará que hay un obstaculo, como un muro.
El pixel si es azul querrá decir que el robot ya ha pasado por esa celdilla, por lo que sera una celda visitada.
El pixel si es blanco quiere decir que es una celda no visitada y dispoible.

Sabiendo esto y siguiendo nuestra prioridades de direcciones movemos el robot por celdas con el pixel blanco y guardando en una lista las celdas adyacentes con pixel en blanco, las llamaremos celdas no_visitadas y nos ayudarán posteriormente para obtener un punto de retorno cuando estemos en un punto crítico. Punto donde todas las celdas adyacentes son o visitadas o innacesibles.
Las celdas visitadas tambien las guardamos en una lista.

Despues de unas iteraciones tendremos el siguiente resultado:

![imagen](https://github.com/Josetost/Robitca/assets/73531592/168d0fc3-4698-4273-82e4-558c8505f360)

El punto azul inddica donde esta el robot actualmente.

Si seguimos ejecutando el codigo, el robot eventualmente se encontrará en un punto crítico.

![imagen](https://github.com/Josetost/Robitca/assets/73531592/fa962b4d-da0d-4864-8a91-5c33791c7e66)

En este caso, el robot deberá de encontrar un punto de retorno, para ello vamos analizando todas las celdas no_visitadas con las visitadas hasta encontrar una que no haya sido visitada, en ese momento deberemos de crear una ruta desde el punto en el que estamos hasta el no_visitado.

#### Return Point

Para obtener la ruta, en mi caso he recreado en una matriz el escenario que tenemos. Es una matriz 33x33 donde todos los puntos son "0" y la posición actual del robot una "X". Segun va avanzado el robot se va actualizando esta matriz modificando el "0" por una "X" con lo que despues de ciertas iteraciones tendremos la siguiente representacion (igual a la anterior caputra).

![imagen](https://github.com/Josetost/Robitca/assets/73531592/b6629439-5c87-4a9b-9d8a-9e6d06d592b6)

Como se puede ver estamos en el mismo punto crítico que antes. Para encontrar el punto incluimos un algortimo BFS que no encuentre la ruta, y modificamos las coordenadas por direcciones, izquierda, derecha, arriba, abajo. Obteniendo:

![imagen](https://github.com/Josetost/Robitca/assets/73531592/c3d9dbb1-f16e-4452-9d64-6cf5baa6360b)

Resultado final con toda la ruta completa (Los puntos azules gordos son return points):

![imagen](https://github.com/Josetost/Robitca/assets/73531592/b61fcca0-4e8c-42e6-9b85-c475c1ed1b77)

Con esto ya tenemos completada todo el algoritmo BSA para poder continuar con el siguiente paso.
 
### Movimiento

El siguiente paso es mover todo el codigo de local a unibotics y calcular el movimiento del robot.

#### Regresion

Para saber la posicion del robot necesitamos aplicar regresión lineal al mapa, 

![imagen](https://github.com/Josetost/Robitca/assets/73531592/07b0f016-6666-473c-a154-ccdc9cd65d61)

#### Primitivas de movimiento

Una vez tenemos localizado al robot dentro de nuestro mapa, tenemos que saber como moverlo, para ello el robot sigue el siguiente esquema

![imagen](https://github.com/Josetost/Robitca/assets/73531592/3d37ce68-603d-483e-9734-c09344483384)

Sabiendo esto para calcular la direccion debemos de mover el robot hasta que este este muy cercano a esas direcciones.

### Seguir ruta

Para esto nos creamos una lista donde vamos a guardar todos los pasos que hay que seguir para hacer la ruta completa que nos devuelve el algoritmo BSA, junto con la ruta a los puntos de retorno. Luego simplemente tenemos que seguir los pasos, si nos dice izq, avanzar una celda hacia la izquierda...

#### Movimiento.

Para mover el robot una celda, necesitamos saber la dirección a la que nos queremos mover, si queremos avanzar hacia la izquierda necesitamos primeramente orientar el robot en esa direccion y posteriormente avanzar una celda.

Para obtener esto el metodo que yo he seguido ha sido un poco a "ojo de buen cubero", es decir, printeaba la posicion del robot y luego avanzaba el robot aproximadamente una casilla y volvia a printear la posicion, con ello obtuve la diferencia de posicion que es una celda, obteniendo un valor aproximaodo de 0.27.

Con esto ya podemos movernos hacia todas las direcciones.

## Resultado

[Ejecucion1.webm](https://github.com/Josetost/Robitca/assets/73531592/0192d6d3-5638-427d-b9ae-27fe3874c79e)


[Ejecucion2.webm](https://github.com/Josetost/Robitca/assets/73531592/7345eee3-84c2-427e-8a46-0f47b5a7007d)


## Problemas conocidos.
Como para calcular el movimiento del robot se usa cuantos pixeles se ha movido, necesitamos una regresión lineal muy exacta para que no haya ningun problema. En mi caso en ciertas partes del mapa el robot necesita avanzar un poco más de lo que puede por lo que lleva a colisionar con el obstaculo, independientemente de que este este engordado. Este problema se solucionaria consiguiendo una posicion más exacta del robot, con una regresion lineal más exacta, o incluso con varias para distintas zonas de la casa. Por falta de tiempo no he podido añadir esta mejora y dejo el video para comprobar que se choca en ciertas zonas a veces, pero moviendo minimamente el mapa este continua con su trayecto.

[Problema.webm](https://github.com/Josetost/Robitca/assets/73531592/93284f44-709f-4f05-a2b7-2455dd0f2ff8)





