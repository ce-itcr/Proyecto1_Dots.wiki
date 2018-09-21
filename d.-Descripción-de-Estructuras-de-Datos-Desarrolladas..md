# Estructuras de Datos.

Para el presente proyecto, se requería utilizar Estructuras de Datos Lineales. En nuestro caso particular utilizamos las siguientes:


1. Listas Enlazadas
2. Cola de Jugadores (Queue)
3. Diccionario (HashMap)

## 1. 
Descripción: Las listas enlazadas son listas que están compuestas por nodos, estos nodos tienen el dato deseado y la dirección del nodo anterior a el, en el caso del último nodo el siguiente tiene un valor de "null". Para acceder a la lista se tiene que tener la dirección del último nodo que se agrego y se va ir recorriendo la lista llamando al siguiente nodo encontrar el dato deseado o hasta llegar al final de la lista.

Implementación: Para implementar la las listas enlazadas se creo una clase "NodeList" que tenga el valor del siguiente nodo, el nombre del punto y un valor para otra lista. Esta clase contiene dos constructor, setters y getters y por ultimo un "display" de los datos. Después de esto se va crear otra clase llamada "List" que va tener el valor del último nodo que se agregó, también va tener dos constructores, uno que cree un nodo con el valor de List y otro que cree un nodo con el valor del nombre del botón y por último va tener una función que llame a la función "display". 


``

## 2. 
Descripción: La cola de jugadores o Queue, estas listas tienen comportamiento FIFO (First in First Out).

Implementación: Para implementar la cola se va crear las dos operaciones necesarias de las listas de cola enqueue y dequeue estas van a servir para hacer que los clientes entren en cola hasta que termine el juego que esta en proceso o hasta que entre un segundo jugador, cuando se cumplen los dos casos se van a remover de la lista los primeros usuarios en entrar y se van a ingresar al juego. 


``


## 3. 
Descripción: 

Implementación:


``


<p align="center">
<a href = ""><img src="https://github.com/DotsCE1103/Proyecto1_Dots/blob/master/src/img/LOGOcolored.png" width="200"/>
</p>
