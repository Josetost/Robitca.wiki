# Practica 1: Vacuum cleaner

El objetivo de esta práctica era crear un robot que recorriera toda una habitación en el menor tiempo posible.

![imagen_2022-06-16_180533223](https://user-images.githubusercontent.com/73531592/197405522-d6ad739a-fda6-47a8-a0b4-b607e7e920ce.png)


Para conseguir este objetivo cree una maquina de estados la cual pasaba por los siguientes estados; Avanzar, espiral, retroceder y girar.


* **Avanzar**: Este es el primer estado y simplemente avanza hasta que se choque con un muro que pasa al siguiente estado.


* **Retroceder**: En este estado retrocede un poco para que al girar no se este chocando con la pared.

* **Girar**: Este estado gira una cantidad aleatoria entre unos valores definidos.

* **Espirar**: Este es un estado especial al cual solo se accede cuando han pasado 60 segundos y el funcionamiento es hacer una espirar hasta que se choca con un muro que entonces pasa al estado de retroceder y vuelve el bucle.

Video de mustra de la ejecucion del algoritmo.

[Vaccum Cleaner](https://youtu.be/qs9TUyPugac)

Como el código es pseudoaleatorio en cada ejecución se consiguen resultados distintos, aquí hay otra ejecucion pero esta vez de 7 minutos.

![Captura de pantalla de 2022-06-16 01-05-26](https://user-images.githubusercontent.com/73531592/197405531-4b3617f1-b5d4-4ee9-922a-f49b7f38fd4a.png)
 
