# Navegación Global: GPP
El objetivo de esta practica es realaizar una navegacion global con el uso de un mapa y el algoritmo del descenso del gradiente, algoritmo que consiste en ir disminutendo la intensidad del pixel del mapa segun este se vaya alejando de la meta, hasta llegar a nuestro robot.

## Resolucion Gradiente
Para resolver el ejercicio primeramente es necesario implementar nuetro algorimo del descenso del gradiente, para ello a partir del punto de destino vamos calculando los pixeles proximos y dandole un valor de coste, que será ademas la intensidad con la que se vera el pixel en el mapa, hasta llegar al pixel donde se encuentre nuestro robot. Cada pixel más alejado de la meta será de mayor intensidad que los anteriores.

Tenemos que tener en cuenta, gracias al mapa, cuales son las paredes, a las cuales no le daremos valor y se quedaran en negro, pero a los pixeles cercanos a estos muros le daremos un valor de coste grande para que el coche no vaya pegado al muro y realice una naegacion más segura.

Además para que el gradiente sea más rapido a la hora de construirse hay comprobar que el pixel que estamos calculando no lo hayamos calculado ya o que este dentro de una zona de muros.

Una vez calculado el gradiente nos quedará algo asi despues de señalarle un destino a nuestro robot.

![imagen](https://user-images.githubusercontent.com/73531592/212535943-9fc656f2-dc53-4ebf-9344-484a029bdd02.png)

## Resolucion Navegación
La navegacion es bastante sencilla puesto que se basa en el valor de coste de nustro gradiente. Para realizarla primeramente debemos seleccionar un radio de X pixeles respecto a nuestro robot. En este radio comprobamos el valor de coste de cada pixel y seleccionamos el que sea menor, puesto que como el gradiente va de menos a más, para llegar a la meta necesitaremos seguir los pixeles con menor numero de coste consecutivamente hasta llegar a la meta.

Una vez obtenido el pixel con menor coste dentro de nuestro radio, necesitamos que el robot se oriente hacia el y avance, para ello se usa la funcion atan que nos da una velocidad angular para alcanzar el punto y para la velocidad lineal le damos una constante.

Este proceso de ver que pixel tiene menor coste dentro del radio del robot se repite indefinidamente hasta que el coche este dentro de otro radio muy cercano al punto de destino, punto en el cual la navegacion parara y habremos llegado a nuestro destino.





Para la navegación lo que hacemos es explorar en un radio X del robot el punto con menor coste, una vez obtenido este punto el robot se dirigirá hacia este con el uso de la función atan, que nos ayuda para calcular la orientación de nuestro robot, y una velocidad constante. Este proceso se repite indefinidamente hasta que nuestro robot este dentro de un rango cercano a nuestro destino.


[Video de muestra de la ejecucion.](https://user-images.githubusercontent.com/73531592/208153838-0bee13f4-2b5b-40dc-aa7d-bd0ec6dfebef.mp4)

