# GateLinkedList
Esta estructura consiste en una lista enlazada, cada nodo es una compuerta. De esta manera se guardan las compuertas para posteriormente poder ser accedidas desde esta lista y realizar las operaciones necesarias.

Esta estructura posee los métodos más básicos de una lista enlazada ya que solo se implementaron los necesarios para resolver el problema.

### Algunos de sus métodos implementados son:

**isEmpty():** devuelve true si la lista está vacia, false de lo contrario.

**addGate(Gate):** agrega una compuerta al final de la lista.

**get(int):** devuelve la compuerta que se encuentra en el indice que se pasa por parametro.
 
**getById(String):** busca una compuerta en la lista que tenga el mismo id que se pasa por parametro, si lo encuentra lo devuelve y de lo contrario devuelve null.

**find(Gate):** busca la compuerta que se le pasa por parametro, si la encuentra devuelve true y de lo contrario false.

**remove(Gate):** elimina la compuerta que se le pasa por parametro, si no la encuentra no hace nada.

# Gate
Esta clase se puede considerar una estructura debido a que almacena una gran cantidad de datos correspondientes a una compuerta, y sus métodos para su funcionamiento.

###  Algunos de sus **atributos más importantes** y su función son los siguientes:

**enum GateType:** este enum posee los 7 diferentes tipos de compuertas, se utiliza para diferenciar cada compuerta ya que cada compuerta posee un atributo **type** de tipo GateType.

**gateID:** identificador único de cada compuerta.

**locked:** flag que cuando es true no permite a la compuerta ser arrastrada en la pantalla, esta se utiliza para evitar que se arrastre cuando está conectada a otras compuertas y así evitar problemas con las lineas que las conectan, este algoritmo se detalla en el apartado E) Descripción detallada de los algoritmos utilizados.

**gatesQuantity:** este atributo es static y lleva el control de la cantidad de compuertas que se han creado.

**value:** almacena el valor de la compuerta (0 / 1)

**inputs:** ArrayList de tipo compuerta que almacena las entradas que posee la compuerta.

**output:** almacena la compuerta que tiene como salida la compuerta actual.

**lines:** ArrayList de tipo Line que almacena las lineas asociadas a esta compuerta (conexión entre la compuerta actual y su salida o compuerta actual con sus entradas).

**previusGateOutputID:** almacena el ID de la compuerta anterior si esta compuerta es una salida.

**cantTrue/cantFalse:** variables auxiliares que ayudan a calcular el resultado de la operación de sus entradas según el tipo de compuerta, ejemplo: Si es un AND y su cantFalse>0 entonces el resultado de su salida será false. Este calculo se detalla en el apartado E) Descripción detallada de los algoritmos utilizados.

### Algunos de sus métodos más importantes son:

**findInput(String):** busca si en sus entradas se encuentra una compuerta con el ID pasado como parametro.

**setInputOutputLocations():** controla la ubicación de sus entradas y salida en la pantalla, este algoritmo se detalla en el apartado E) Descripción detallada de los algoritmos utilizados.

**calculate():** este método es el más importante, ya que hace el cálculo de resultado de su salida según sus entradas, este simplemente consiste en revisar los valores de sus entradas y según el tipo de compuerta que sea se asigna un valor a su atributo value (1 para true, 0 para false). Este algoritmo esta codificado de forma que funcione con otro algoritmo que se encuentra en la clase Model la cual posee otro calculate() recursivo y la lista de compuertas, de esta forma irá llamando a los calculate() de cada compuerta recursivamente hasta llegar al inicio y se devolverá resolviendo aquellas que dependian de otras compuertas anteriores (entradas), este algoritmo se detalla en el apartado E) Descripción detallada de los algoritmos utilizados.

# Line

# Model

# WorkspacePanel