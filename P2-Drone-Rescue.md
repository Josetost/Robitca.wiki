# Dron de rescate

# Objetivo

El objetivo de esta práctica es programar un drone que debera ir a cierta ubicacion donde se encuentra un barco que se ha hundido y encontrar el numero de naufragos que hay en la zona.

## Resolución

Para resolver el problema hay que seguir una serie de pasos, el primero ir a la zona indicada por las coordenadas, luego habra que navegar por la zona reconociendo las caras y por último verificar que las caras que añadimos son distintas y no añadimos 2 iguales.

### Coordenas Globales a coordenadas del mapa.
Para conseguir llegar a las coordenas que se nos han mandado necesitaremos pasar las coordenadas globales a coordenadas del mapa para que el robot las entienda y no se vaya a un lugar erroneo.
Para conseguirlo se puede hacer uso de una pagina web que te hace la conversion automaticamente pasandole ciertos parametros, lo que nos daba que las coordenadas a las que debiamos ir eran (-40, -30), pero además de la x y la y necesitamos comandarle una coordanada z, en mi caso elegi z = 2.

### Recorrer la zona.
Para recorrer la zona el drone hace una espirar invertida, es decir, empieza el el extremo de la espiral y se va cerrando cada vez mas hasta terminar por completo.
Además esta espiral no es redonda, sino que es cuadrada, esto se debe a que comandar velocidades para ejecutar la maniobra para conseguir una espiral redonda era una tarea muy compleja y daba fallos, por lo que decidi hacer la espirar a base de comandar al robot coordenadas para que se desplazara a ellas.

### Reconocimiento de caras
Mientras el robot esta navegando por el area del naufragio esta constantemente buscando personas. Para ello se usa opencv y las caras que se nos han proporcionado. El programa va leyendo las imagenes y verificando se es una cara o no. En caso de ser una cara además hay que hacer otra operacion para ver si ya la hemos registrado. El algoritmo de esta operacion es basicamente coger un area desde el momento que capuramos una cara y guardarlo en un array, si posteriormente encontramos otra cara que interfiera en ese radio, supondremos que el robot ya la ha detectado anteriormente y la obviaremos. Esto puede llegar a traer problemas si las personas estan muy juntas, pero no se da el caso. El único problema grave es que consume bastante el programa, por lo que el RTF no es muy elevado y los FPS de gazebo tampoco por lo que no pilla todas las imagenes y puede llegar a saltarse caras sin querer. Esto lo intente arreglar haciendo que la espiral fuera disminuyendo muy poco para hacer más pasadas por el mismo lugar y intentar agregar un poco de robustez al programa.

## Resultado

https://user-images.githubusercontent.com/73531592/214133059-780b7ac0-d101-4411-8da4-b031f64ef247.mov


https://user-images.githubusercontent.com/73531592/214133078-5c7450d3-825d-4871-a767-265b2458eb9f.mov







