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

Esta estructura es el modelo de las lineas que se trazan en el panel de la aplicación para hacer las conexiones entre las compuertas. Esta estructura solo conteniente atributos, ya que su comportamiento se implementa en el panel. (Clase WorkspacePanel). 

En el apartado E) de la wiki se encuentra la explicación detallada de como se trazan estas lineas.

### Los atributos de esta estructura son los siguientes:

**x1, y1, x2, y2:** estas variables almacenan los el punto de inicio (x1, y1) y el punto final (x2, y2) de la linea.

**tail, peak:** estas son las compuertas que conectan la linea, tail sería la compuerta que se encuentra en el inicio y peak sería la compuerta que se encuentra al final, (este orden realmente no afecta ya que las compuertas tienen diferenciados sus atributos de entrada y salida.

**tailDeleteLabel,peakDeleteLabel:** estos atributos son labels que se encuentran en los extremos de la linea y tienen una "X" roja. Su función es eliminar la linea graficamente si son clickeados, y también eliminar la conexión entre las compuertas.

# Model

Para esta clase se utiliza el patron de diseño Singleton, la razón de esta decisión es porque esta clase almacena todas las compuertas y lineas que se encuentran en el panel, por lo que no se debe instanciar más de una vez. Para la caracteristica de guardar y recuperar modelos, lo que se hará será guardar las listas que posee el modelo que se desea guardar y cuando se recuperé se agregarán todos los elementos de estas listas a las listas del modelo **único** que tiene el programa. 

En esta clase también se hacen los cálculos de los resultados de la tabla a mostrar, ya que en esta clase se encuentran todas las compuertas que se han creado y se utilizarán en el cálculo.

### Sus atributos son los siguientes:

**gateList:** es una lista de tipo _GateLinkedList_ (se explica su comportamiento y estructura al inicio de este apartado) que almacena las compuertas que se han creado.

**lineList:** es una lista que almacena las lineas de tipo _Line_ (esta también se explica en este apartado) que se han creado para conectar las compuertas.

**inputList:** es una lista que almacena las entradas de las compuertas que no dependen del resultado de una operación, más bien son las que decidiran el resultado de la compuerta que las tienen como atributos de entrada. En otras palabras esta lista almacena las proposiciones iniciales que tiene el modelo actual, (i<1>, i<2>, etc). Estas compuertas se les puede asignar un valor para mostrar el resultado de la simulación para el caso especifico que se desea.

**outputlist:** misma responsabilidad que la inputList pero con las compuertas que son solo de salida.

### Algunos de sus métodos son los siguientes:

**generateColumnNames():** este método genera un arreglo de Strings con el nombre de todas las proposiciones iniciales y todas las compuertas de salida finales, este arreglo se utilizará para nombrar las columnas de la tabla resultante.

**generateTable(int):** recibe la cantidad de proposiciones que tendrá la tabla, y generará una matriz/tabla de tamaño [2**n][n*] donde cada columna será los posibles valores de cada proposición combinando las diferentes proposiciones para conseguir en cada fila una combinación diferente. Este algoritmo se explicará a detalle en el apartado E)

**calculateEachIteration(int[][], Object[][]):** recibe la tabla/matriz que se generó en el método _generateTable(int)_ modificada con las n columnas de las proposiciones de salida y también recibe otra matriz/tabla tipo Object que es la que se utilizará para generar la tabla graficamente. Este método hace las n iteraciones necesarias para calcular todos los posibles resultados de las salidas según todas las combinaciones de valores iniciales posibles (2**n cantidad de proposiciones), en cada iteración pasará los valores de dicha combinación de valores a otro método que calculará el resultado de dicha combinación.

Ejemplo de iteraciones para 2 proposiciones: 

i<1> = 1, i<2> = 1

i<1> = 1, i<2> = 0

i<1> = 0, i<2> = 1

i<1> = 0, i<2> = 0


**calculate(Object [][], int):** recibe la matriz que almacenará todos los datos de la tabla e irá llenando las columnas de resultados (o<n>).
Para este calculo se utiliza un algoritmo recursivo que se detallará en el apartado E).