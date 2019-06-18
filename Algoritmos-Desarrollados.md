## Bubblesort
Se uso el bubblesort para acomodar la cadenas de string para ejecutar el algoritmo de Huffman
El bubblesort se encarga de acomodar una lista paso por paso de modo que recorre la lista tantas veces como necesite solo intercambiando lo elementos si el elemento en la posicion a-1 es mayor que el de la posicion a. De manera que es como una burbuja, este algoritmo corre una y otra vez hasta que ya no hayas cambios en alguna corrida.

## Huffman
El codigo de Huffman tiene una funcionalidad parecida con el arbol heap, puede funcionar para las imagenes.
Para este codigo necesitamos una cadena de strings y la cantidad de frecuencias por cada caracter y se debe de seguir el siguiente procedimiento.

* Entra string message.
* Calcula pesos (cuentan todos los caracteres, inclusive espacios y signos de puntuacion).
* Se ar rma un arbol con primeros dos elementos de menor peso.
* EL nuevo elemento tiene la suma de sus frecuencias.
* Se inserta en lista respetando el orden de menor a mayor.
* Repite.

### Ejemplo:

Como ejemplo vamos a aplicarlo a la cadena “tres_tristes_tigres”. Hay que tener en cuenta los
espacios en blanco para codificar la cadena completa.
1. Primero. Asignamos la frecuencia de aparición (absoluta o relativa) a cada carácter
de la cadena. t (4) r (3) e (3) s (4) _ (2) i (2) g (1).
2. Segundo. Ordenamos de menor a mayor los caracteres según su frecuencia. Si se
repiten las frecuencias no importa. g (1) _ (2) i (2) r (3) e (3) t (4) s (4).

3. Tercero. Creamos un árbol con un único nodo por cada carácter (con su respectiva
frecuencia).
4. Cuarto. Cogemos los 2 arboles con menos frecuencia y los unimos compartiendo un
nuevo nodo raíz que contiene la suma de las frecuencias. Además etiquetamos la
arista del nodo derecho con un 1 y del nodo izquierdo con un 0.
5. Quinto. Repetimos el paso anterior hasta que sólo quede un árbol.

Ahora recorremos las ramas desde las hojas hasta el nodo raíz apuntando las etiquetas
de cada rama. El código de cada hoja será el inverso de cada una de las secuencias
obtenidas. En el ejemplo, para el carácter “r” recorremos desde su hoja hasta la raíz
obteniendo la secuencia 110 por lo que el código de Huffman asociado al carácter “r”
es el inverso 011.
Para el resto de los caracteres tenemos la siguiente asociación:
* s 10
* t 11
* e 001
* r 011
* i 010
* _ 0001
* g 0000

Ejemplo tomado de apuntes de clase Semana 15