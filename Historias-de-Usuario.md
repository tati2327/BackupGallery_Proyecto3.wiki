
### Historia de Usuario 1 

***

> * Como usuario quiero imprimir una matriz de 10x10 para ver el movimiento del gladiador. 

### Historia de Usuario 2

***

> * Como usuario al iniciar el juego quiero ver una pantalla al inicio, durante y al final del juego para ver cuando empieza a correr el gladiador y todo su progreso hasta atravesar la matriz. 

### Historia de Usuario 3

***

> * Como usuario quiero que por iteración se coloquen 3 obstáculos al azar en distintas posiciones de la matriz para que el juego tenga dificultad y el gladiador no pueda completar el laberinto fácilmente. 

### Historia de Usuario 4

***

> * Como usuario quiero que el gladiador se mueva en la matriz según una lista de coordenadas para tener control de su ruta

 ### Historia de Usuario 5 

***

> * Como usuario quiero 3 torres diferentes para poner varios obstáculos en la matriz

### Historia de Usuario 6 

***

> * Como usuario quiero ver en funcionamiento el algoritmo A* para que encuentre la mejor ruta del gladiador

###  Historia de Usuario 7

***

> * Como usuario quiero que mi gladiador se seleccione de una población inicial para poder aplicarle algoritmos genéticos

### Historia de Usuario 8

***

> * Como usuario quiero que mi gladiador tenga distintas característica para así saber cual de es el mejor gladiador entre mi población 

### Historia de Usuario 9

***

> * Como usuario quiero correr el algoritmo A* y que este me retorne una lista de coordenadas para que el gladiador siga esa ruta 

### Historia de Usuario 10
***

> * Como usuario quiero llevar un contador de la cantidad de iteraciones corridas para saber cuando aplicar movimiento a las torres o agregar más y cuantas generaciones han pasado

### Historia de Usuario 11 

***

> * Como usuario quiero saber si el gladiador logró o no logró salir del laberinto para terminar el juego o enviar a otro gladiador

### Historia de Usuario 12

***

> * Como usuario quiero poder enviar datos entre un servidor y un cliente para que mi servidor maneje la lógica del juego 

### Historia de Usuario 13

***

> * Como usuario quiero que las torres se agreguen cada  iteración para aumentar la dificultad del juego

### Historia de Usuario 14

***

> * Como usuario quiero ver animación en los ataques de las torres para que se vea de donde está siendo atacado el gladiador

### Historia de Usuario 15

***

> * Como usuario quiero ver los datos del gladiador que está en la matriz para saber sus características

### Historia de Usuario 16

***

> * Como usuario quiero ver un cronómetro del tiempo que se tomo el A* en calcular la ruta para saber su eficiencia

### Historia de Usuario 17

***

> * Como usuario quiero escoger el gladiador más fuerte de una población para enviarlo al laberinto 

### Historia de Usuario 18

***

> * Como usuario quiero que las torres bajen la resistencia del gladiador para eliminarlo

### Historia de Usuario 19

***

> * Como usuario quiero que cada iteración se corra una después de otra para intentar que al menos un gladiador complete el laberinto

### Historia de Usuario 20

***

> * Como usuario quiero que después de cada iteración los gladiadores tengan una evolución y mejoren para que puedan salir del laberinto o lleguen cada vez más lejos

### Historia de Usuario 21

***

> * Como usuario quiero imprimir al final de la partida un gráfico de estadísticas para ver la evolución de los gladiadores 

### Historia de Usuario 22

***

> * Como usuario quiero mover las torres una posición por cada movimiento del gladiador cada 3 iteraciones para que la dificultad aumente

### Historia de Usuario 24 

***

> * Como usuario quiero manejar los datos de los gladiadores para representarlos en un gráfico 

### Historia de Usuario 25

***

> * Como usuario quiero finalizar el juego para completarlo y mostrar un gráfico de evolución 

***

***


### Tareas por Historia de Usuario
 * Historia de Usuario 1:
> 1. Crear una matriz 10x10
> 2. Imprimir la matriz en pantalla
* Historia de Usuario 2:
> 1. Crear diferentes ventanas donde estén menú principal, juego, datos y gráfica después de finalizado el juego. 
> 2. Poder pasar de una a otra ventana por medio de botones o de ciertas acciones (que se haya terminado el juego)
* Historia de Usuario 3:
> 1. Colocar aleatoriamente 3 torres de cualquier tipo en la matriz de 10x10
* Historia de Usuario 4:
> 1. Hacer una función que reciba una lista de coordenadas 
> 2. Hacer que el gladiador se mueva según las coordenadas que está recibiendo de dicha lista
> 3. Mostrar gráficamente el movimiento del gladiador
* Historia de Usuario 5:
> 1. Hacer clase torre
> 2. Hacer clase flechas
* Historia de Usuario 6:
> 1. Implementar el algoritmo A*
> 2. Hacer pruebas que determine que el algoritmo funciona correctamente
* Historia de Usuario 7:
> 1. Crear un algoritmo genético 
> 2. Crear una población base
* Historia de Usuario 8:
> 1. Crear la clase gladiador 
> 2. Asignar todas las variables importantes al gladiador
> 3. Asignar una resistencia según diferentes características 
> 4. Unir el algoritmo genético con la clase gladiador
* Historia de Usuario 9:
> 1. Aplicar el algoritmo funcional A* a la matriz de 10x10
> 2. Que el algoritmo retorne una lista de coordenadas x, y para enviarlas al gladiador y este se mueva
* Historia de Usuario 10:
> 1. Hacer diferentes iteraciones metiendo gladiadores al laberinto 
> 2. Cada vez que un gladiador entre es una iteración 
> 3. Llevar un contador de estas iteraciones
* Historia de Usuario 11:
> 1. Hacer que el gladiador llegue al final del laberinto
> 2. Enviar un booleano de si llegó o no para llevar un seguimiento del gladiador
* Historia de Usuario 12:
> 1. Hacer un servidor 
> 2. Hacer un cliente 
> 3. Comunicarlos y enviar mensajes entre ellos
* Historia de Usuario 13:
> 1. Cada iteración agregar aleatoriamente tres torretas
> 2. Correr el algoritmo A*, sí no tiene solución reacomodar las torretas
* Historia de Usuario 14:
> 1. Hacer que las torres ataquen a los gladiadores 
> 2. Animar la flecha de una torre hacia un gladiador
* Historia de Usuario 15:
> 1. Imprimir en pantalla la generación del gladiador  y sus características 
* Historia de Usuario 16:
> 1. Poner un cronómetro desde que el gladiador entra al laberinto hasta que sale o muere
* Historia de Usuario 17:
> 1. Seleccionar el gladiador más fuerte de una población basándose en sus características y enviarlo al laberinto
* Historia de Usuario 18:
> 1. Bajar la resistencia del gladiador sí es golpeado por una torre
> 2. Identificar qué el gladiador está a pasando cerca de una torre y atacarlo.
* Historia de Usuario 19:
> 1. Después de que un gladiador terminó, enviarlo de vuelta
> 2. Traer otro gladiador mejor calificado después de la mutación 
* Historia de Usuario 20:
> 1. Aplicar el algoritmo genético a la población después de cada iteración 
> 2. Eliminar los más débiles 
* Historia de Usuario 21:
> 1. Enviar información de cada gladiador al cliente para que lo imprima
> 2. Enviar información al cliente del gladiador que entra al laberinto 
> 3. Enviar información al cliente de las funciones que tiene que correr 
* Historia de Usuario 22:
> 1. Cuando el juego termine presentar un gráfico de la mejora de los gladiadores a través del tiempo
> 2. Abrir una pantalla nueva para imprimir la información y el gráfico 
* Historia de Usuario 23:
> 1. Cada 3 iteraciones si un jugador se mueve mover una posición todas las torres
> 2. Correr el A* y si no hay solución reacomodarlas
* Historia de Usuario 24:
> 1. Tener toda la información de todos los gladiadores que han pasado al laberinto (puede ser un txt) 
* Historia de Usuario 25:
> 1. Finalizar el juego
> 2. Condición de parada para cerrar venta
> 3. Desplegar el gráfico de progreso
> > 
***
