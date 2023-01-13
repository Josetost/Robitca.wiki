# Resumen

Esta practica consiste en realizar un aparcado automatico de un coche en un aparcamiento cuando el coche esta orientado perfectamente en la carretera y cuando empieza desviado de la carretera. 

# Resolución

Para realizar el ejercicio he hecho uso de una maquina de estados,

## Orientacion
El primer paso es comprobar si nuestro coche esta orientado en la direccion correcta, en caso de que no lo esté este se orienta adecuadamente para poder circular y posteriormente aparcar en la zona especifica.

## Buscar sitio
Una vez comprobado el primer paso, necesitamos encontrar el aparcamiento, para ello se le comanda una velocidad lineal al coche y con ayuda del laser derecho va comprobando si hay un hueco suficientemente grande como para poder aparcar.

## Aparcado
Este paso conlleva una serie de pasos intermedios.

### Avanzar x metros.
El primer paso para llevar acabo el aparcado de nuestro vehiculo es avanzar hasta que el laser trasero de unas mediciones de infinito, cuando esto pase nuestro coche estara suficientemente alejado del coche trasero como para comenzar la maniobra de aparcado.

### Angulo de aparcar.
Ahora necesitamos colocarnos a cierto angulo para empezar a dar marcha atras. Este angulo lo conseguimos comandando una velocidad lineal negativa y una velocidad angular positiva.

### Retroceder.
El siguiente paso es retroceder hasta que el laser trasero nos de unas mediciones especificas. Esto nos ayudara a saber cuando el coche puede enderezarse sin que quede la mitad del coche cortando la carretera.

### Alineacion.
Una vez que esta medición este completada simplemente nos falta enderezar el coche, para ello comandamos velocidad lineal positiva y velocidad angular positiva hasta que nuestro angulo sea igual al que teniamos antes de empezar la maniobra de aparcar.

# Demostración.

[Video orientado:](https://user-images.githubusercontent.com/73531592/212390419-ff29aba4-0c29-49e3-9933-28744d9ddfef.mp4)


[Video desorientado:](https://user-images.githubusercontent.com/73531592/212390726-dfb51742-cac9-44e7-872f-51edc16cee93.mp4)




https://user-images.githubusercontent.com/73531592/212390820-2462c593-54e1-440d-9fb9-093b7f729de3.mp4


https://user-images.githubusercontent.com/73531592/212391237-6474890e-2076-4408-b63d-2c50424d120e.mov





