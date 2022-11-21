# NAVEGACIÓN LOCAL CON VFF

Para esta práctica teníamos que conseguir que un coche F1 fuera a todos los puntos repartidos por el circuito a través de los vectores de fuera.

 

Necesitamos tres vectores de fuerza; atractivo, repulsivo y la resultante.

Para calcular la fuerza atractiva simplemente necesitamos obtener las coordenadas de nuestro primer punto y normalizarla para que no sea excesivamente grande y pueda esquivar obstáculos cuando sea el caso.

 

La fuerza repulsiva se calcula obteniendo todas las medidas del láser, haciendo la media y luego normalizarla al igual que la anterior para que el número tenga sentido.

 

Y, por último, la fuerza resultante simplemente era la resta de la atractiva menos la repulsiva.

 

Con esto ya teníamos todas las fuerzas necesarias para realizar la práctica, pero aun faltaba que el robot fuera hacia el punto. Para ello simplemente use una velocidad lineal y la función atan para que el coche se alineara con el vector resultante.

[Video de muestra de la ejecucion.](https://user-images.githubusercontent.com/73531592/203023455-be6cd0fe-bb56-4e02-bf1a-ade56a0a2443.mp4) 


