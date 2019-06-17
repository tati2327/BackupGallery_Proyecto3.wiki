# Listas genéricas

***
Para la realización de este proyecto se utilizaron listas genéricas, las cuales están compuestas por plantillas.

Las plantillas son funciones especiales que pueden funcionar con tipos genéricos. Esto nos permite crear una plantilla de función cuya funcionalidad se puede adaptar a más de un tipo o clase sin repetir el código completo para cada tipo.

En C++ esto se puede lograr usando parámetros de plantilla. Un parámetro de plantilla es un tipo especial de parámetro que se puede usar para pasar un tipo como argumento: al igual que los parámetros de función normales se pueden usar para pasar valores a una función, los parámetros de plantilla permiten pasar también tipos a una función. Estas plantillas de función pueden usar estos parámetros como si fueran cualquier otro tipo regular. 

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
template<typename T>
class Node {
public:
    Node<T>* next; /*!< Puntero al siguiente nodo*/
    T data; /*!< Dato que almacena el nodo */

    T getValue();
    void setData(T _data);
    void setNode(Node<T>* _node);
    Node<T> * getNext();
};
```
## List
***
La lista esta compuesta de nodos, para crear cada elemento utiliza el método **new()**. 
```
first = new Node<T>;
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
***
Para este provecto se necesitaba una matriz para simular el tablero en el cual se iba a desarrollar el mismo, por lo cual se realizó una matriz apartir de temṕlates, pero esta en lugar de estar compuestas por nodos, esta compuesta por punteros dobles.
```
template<typename T>
class Matrix {
    private:
        int row;
        int col;
        T **data;
        T myData;

    public:
        Matrix();
        Matrix(int rows, int cols);

        void setRow(int r);
        void setCol(int c);
        void setData(int row, int col, T _data);

        T& operator()(int row, int col);
        void show();
};
```