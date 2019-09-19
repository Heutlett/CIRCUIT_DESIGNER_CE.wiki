# GateLinkedList
Esta estructura consiste en una lista enlazada, cada nodo es una compuerta. De esta manera se guardan las compuertas para posteriormente poder ser accedidas desde esta lista y realizar las operaciones necesarias.

Esta estructura posee los métodos más básicos de una lista enlazada ya que solo se implementaron los necesarios para resolver el problema, estos son:

**isEmpty():** devuelve true si la lista está vacia, false de lo contrario.

**addGate(Gate):** agrega una compuerta al final de la lista.

**get(int):** devuelve la compuerta que se encuentra en el indice que se pasa por parametro.
 
**getById(String):** busca una compuerta en la lista que tenga el mismo id que se pasa por parametro, si lo encuentra lo devuelve y de lo contrario devuelve null.

**find(Gate):** busca la compuerta que se le pasa por parametro, si la encuentra devuelve true y de lo contrario false.

**remove(Gate):** elimina la compuerta que se le pasa por parametro, si no la encuentra no hace nada.
