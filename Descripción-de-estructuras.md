# Listas genéricas

***
Para la realización de este proyecto se utilizaron listas genéricas, las cuales están compuestas por plantillas.

Las plantillas son funciones especiales que pueden funcionar con tipos genéricos. Esto nos permite crear una plantilla de función cuya funcionalidad se puede adaptar a más de un tipo o clase sin repetir el código completo para cada tipo.

Un parámetro de plantilla es un tipo especial de parámetro que se puede usar para pasar un tipo como argumento: al igual que los parámetros de función normales se pueden usar para pasar valores a una función, los parámetros de plantilla permiten pasar también tipos a una función. Estas plantillas de función pueden usar estos parámetros como si fueran cualquier otro tipo regular. 

```
  template<typename T>
  void Class<T>::function(T data) {
          return data 
  }
```
## Node
***
Las listas están compuestas por nodos de tipo T (donde T representa cualquier dato por el cual esté compuesta la lista). Cada nodo está compuesto por un **next** y **T data**. El next es para ir entrelazando un nodo con otro de forma que quede una lista enlazada.

```
public class Node <T>{
	
	protected T data;
	protected Node <T> next;
	
	/** Constructor de un Nodo.
	 * @param data - elemento que se guardará en el nodo.
	 */
	public Node(T data){
		this(data,null);
	}
	
	/** 
	 * Constructor de un Nodo. Recibe dos parámetros dato y nodo siguiente.
	 * @param data - elemento que se guardará en el nodo.
	 * @param next - Valor del nodo siguiente.
	 */
	private Node(T data, Node <T> next){
		this.data = data;
		this.next = next;
	
	}
}
```
## List
***
La lista esta compuesta de nodos, para crear cada elemento utiliza el método **new()**. 
```
public class SimpleList <T> {
	
	private Node<T> first;
	private int size;
	
	/**
	 * Constructor de una lista vacía.
	 */
	public SimpleList() {
		this.first = null;
		this.size = 0;
	}
```
La lista esta definida con un **first** y un **last**, además de que funciona como pila, los elementos se añaden siempre al final de la lista.
```
template<typename T>
class List {
public:
    Node<T> *first; /*!< Primer elemento de la lista*/
    Node<T> *last; /*!< Ultimo elemento de la lista*/
    Node<T> *curr; /*!< Nodo que funciona para facilitar recorrer la lista en ciertas funciones */

    List();
    void add(T data);
    void deleteNode(T _data);
    void deleteIndex(int index);  
    T getData(int index);
    Node<T> *getNode(int index);
    void show();
    int size();
    T operator [](int index);
    void cleanList();
};
```
## Matrix
Para la Matriz simplemente se uso una lista de listas gracias a hacer las listas con los templates, esto nos permitio generar lo mas parecido a una table que es lo que se busca representar en el IDE, por lo cual almacenabamos la informacion de una manera relativamente comoda y asi de igual manera era sencillo modificar esta metadata. Ademas tambien podemos pasar esta matriz a un JSON para almacenar la base de una manera sencilla ya que solo almacenamos esta matriz y la convertimos luego por medio del algortimo Huffman explicado anteriormente.