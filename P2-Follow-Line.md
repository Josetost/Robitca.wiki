# Sigue líneas PID

 

El objetivo de esta practica era que nuestro coche F1 siguiera la linea roja pintada en el suelo con la ayuda de un controlador PID.

Para conseguir este objetivo lo primero que hice fue crear una mascara para identificar la linea roja y una vez conseguida faltaba poner en ella el centro de esta para que nuestro coche pudiera seguir este punto, ademas de que con este podremos sacar nuestro error para nuestro PID.

El siguiente paso fue crear un simple controlador P, el cual seguia la linea a duras penas y tenia una gran oscilacion y al llegar a cierta curva no podia y se estrellaba contra el muro por lo que pase al siguiente paso; un PI, con este el robot ya hacía todo el recorrido, pero seguía teniendo oscilaciones por lo que pase al PID para intentar quitar toda oscilación pero se mantuvieron de una forma muy leve.

Con esto ya teniamos los giros completados pero a una velocidad constante muy pequeña por lo cual hice que si la velocidad angular era menor que X aumentara la velocidad.

Por ultimo sólo quedaba grabar la prueba y lo hizo en 6 minutos.


[Video de mustra de la ejecucion del algoritmo.](https://user-images.githubusercontent.com/73531592/199475704-77551faa-f104-4756-a9ec-347f2a619273.mp4) 

