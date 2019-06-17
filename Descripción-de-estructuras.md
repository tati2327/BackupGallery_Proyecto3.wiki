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
/**
	 * Retorna el numero de elementos de la lista.
	 * @return tamaño de la lista
	 */
	public int size() {
		return size;
	}
	
	public void deleteall() {
		this.first = null;
		this.size = 0;
	}
	/**
	 * Inserta un dato específico al inicio de la lista. 
	 * @param data  tipo de elemento que soporta la lista. 
	 */
	public void addFirst(T data) {
		Node<T> newData = new Node<T>(data);
		newData.next = first;
		first = newData;
		this.size++;
	}
	
	
	/** 
	 * Añade un dato específico al final de la lista. 
	 * @param data - tipo de elemento que soporta la lista. 
	 */
	public void add(T data) {
		
		if(first == null) {
			
			first = new Node <T>(data);
			this.size++;
			
		} else {
			
			Node<T> aux = first;
			
			while(aux.next!= null) {
				aux = aux.next;
			}
			
			aux.next = new Node <T>(data);
			this.size++;
		}
	}
	
	
	/**
	 * Remueve la primer aparición del elemento específicado de la lista, si este está presente. 
	 * @param data - data que se desea eliminar de la lista.
	 * @return Confirma que el dato es eliminado.
	 */
	public boolean remove(T data) {
		
		Node<T> aux= first, prev = null;
		boolean answer = false;
		
		while(aux != null && !aux.data.equals(data)) {
			prev = aux;
			aux = aux.next;
		}
		if(aux != null) {
			answer = true;
			this.size--;
			
			if(prev == null) {
				first = aux.next;
			} else {
				prev.next = aux.next;
			}
		}
		
		return answer;
	}
	
	
	/**
	 * Remueve el elemento de la posición de lalista especificada.
	 * @param index - Número de la posición de la lista. 
	 * @return Confirma que el dato es eliminado.
	 */
	public boolean remove(int index) {
		
		Node<T> aux= first, prev = null;
		boolean answer = false;
		int count = 0;
		
		while(count != index) {
			count++;
			prev = aux;
			aux = aux.next;
		}
		if(aux != null) {
			answer = true;
			this.size--;
			
			if(prev == null) {
				first = aux.next;
			} else {
				prev.next = aux.next;
			}
		}
		return answer;
	}
	
	/**
	 * Retorna la lista como String.
	 * @return {@link String} - lista.
	 */
	public String showList() {
		
		String rtn = "";
		
		for(Node<T>aux = first; aux != null; aux= aux.next) {
			if(aux.next == null) {
			rtn += aux.data.toString();
			} else {
				rtn += aux.data.toString() + ",";
			}
		}
		return "["+rtn+"]";
	}
	
	
	/**
	 * Método que recibe un indice y muestra(Retorna un String) el data que se encuentra en ese indice de la lista
	 * RECORDAR QUE EL PRIMER INDICE ES CERO
	 * @param index Posicion en la lista del elemento a mostrar
	 * @return String de la lista
	 */
	public String showForIndex(int index) {
		
		Node<T> aux = first;
		int count = 0;
		String answer = "";
		
		while(count != index) {
			count++;
			aux = aux.next;
		}
		if(aux != null) {
			answer += aux.data;
		}
		return "["+answer+"]";	
	}
	
	/**
	 * Retorna el elemento ubicado en la posición especificada en la lista.
	 * @param index - Posición en la lista del elemento a retornar. 
	 * @return dato ubicado en el indice.
	 */
	public T get(int index) {
		
		Node<T> aux = first;
		int count = 0;
		// En lugar de retornar un
		T answer = null;
		
		while(count != index) {
			count++;
			aux = aux.next;
		}
		if(aux != null) {
			answer = aux.data;
		}
		return answer;	
	}
	
	/**
	 * Retorna el elemento dado, en la lista.
	 * @param data - elemento a retornar. 
	 * @return dato que se desea obtener.
	 */
	public T get(T data) {
		
		Node<T> aux = first;
		T answer = null;
		
		while(aux != null) {
			
			if(aux.data.equals(data)) {
				answer = aux.data;
				break;
			}
			
			aux = aux.next;
		}
		
		return answer;
	}
	
	/**
	 * Reemplaza el elemento de la posición especificada en la lista, por el nuevo dato especificado. 
	 * @param data - elemento que será almacenado en la posición especifica.
	 * @param index - indice del elemento a reemplazar.
	 * @return el elemento previo de la posición especificada.
	 */
	public T set(T data,int index) {
		
		Node<T> aux = first;
		T answer = null;
		int count = 0;
		
		while(count != index) {
			count++;
			aux = aux.next;
		}
		if(aux != null) {
			answer = aux.data;
			aux.data = data;
		}
		return answer;
	}
```
## Matrix
Para la Matriz simplemente se uso una lista de listas gracias a hacer las listas con los templates, esto nos permitio generar lo mas parecido a una table que es lo que se busca representar en el IDE, por lo cual almacenabamos la informacion de una manera relativamente comoda y asi de igual manera era sencillo modificar esta metadata. Ademas tambien podemos pasar esta matriz a un JSON para almacenar la base de una manera sencilla ya que solo almacenamos esta matriz y la convertimos luego por medio del algortimo Huffman explicado anteriormente.