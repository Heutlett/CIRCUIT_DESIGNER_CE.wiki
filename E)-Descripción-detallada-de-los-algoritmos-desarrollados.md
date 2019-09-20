_Nota: Las cursivas hacen referencia al nombre de los datos según el código que se muestra en la parte inferior de cada algoritmo de ser necesario._

# Crear/arrastrar nuevas compuertas
Para este algoritmo utilice la parte izquierda de la ventana para crear un palette en el que agregué todas las compuertas disponibles como labels con imagenes.

Todos los labels/compuertas del palette tienen 3 eventos de mouse importantes:
###  mousePressed
Cuando el label/compuerta es presionado se llama a la función _createGate_ que recibe un label modelo, que será el mismo para copiar sus caracteristicas visuales en la copia. La función _createGate_ instancia una nueva compuerta con todas sus caracteristicas necesarias y la almacena en una lista enlazada.

A esta **nueva compuerta** se le añaden 3 eventos de mouse importantes:

**mouseDragged:** llama a la función _dragGate_ que arrastra la compuerta cuando se mantiene el click sobre ella y se arrastra sin soltar.

**mousePressed:** si el usuario seleccionó el borrador entonces llama a la función _removeGate_ y se pasa como parametro para ser borrada.

**mouseReleased:** llama a la función _limitLocation_ que se encarga de verificar si la compuerta se encuentra dentro de los limites del workspace, de lo contrario la reposiciona.

### mouseDragged
Arrastra por el panel la nueva compuerta creada cuando se capturó el click en el evento _mousePressed_ explicado anteriormente.
### mouseReleased
Si la nueva compuerta creada se suelta fuera de los limites del workspace esta se borra, en caso contrario se agrega al workspace y se definen las localizaciones  de sus entradas y salidas.

# Generar las diferentes iteraciones según la cantidad de entradas para la tabla resultante.

_Nota: (2^n) se refiere a 2 elevado a la potencia n, no se utilizan asteriscos debido a que el editor de texto lo interpreta como un cambio de formato._

Estudiando el comportamiento de las tablas de proposiciones según incrementa su número de proposiciones noté que el orden siempre es el mismo pero incremental, y este orden se comporta de manera que las (2^n) cantidad de valores que tiene cada proposición se van llenando con 1s y 0s cambiando cada (2^n-i)/2 de 1 a 0 y de 0 a 1. (i = iteración = proposición).

De esta manera desarrollé el siguiente algoritmo:

Se crea un método que recibe las n cantidad de proposiciones iniciales que conformarán la tabla. Se crea una matriz _table_ en la cual las columnas son las entradas y las filas serían las distintas combinaciones de valores que pueden tomar las proposiciones. Para llenar esta tabla con combinaciones diferentes en cada fila se utilizan dos for (for anidado) para ir llenando todos los espacios de la matriz. Se tiene una variable _number_ que tendrá el valor que se insertará en cada campo de la fila (sea 1/0) e irá cambiando a medida que se cumplen la cantidad de (2^n-i)/2 _repetitions_ repeticiones. Para controlar cuando se llega a la cantidad de repeticiones de (2^n-i)/2 _repetitions_ se utiliza un contador _counter_ que irá incrementando hasta llegar a (2^n-i)/2 _repetitions_ , al llegar a esa cifra cambiará el valor de la variable _number_ que guarda el número que se ingresará (1 a 0 or 0 a 1) y el contador _counter_ volverá a ser 0.

`

	public int[][] generateTable(int n) {
		
		int number = 1;
		int [][] table = new int[n][(int) Math.pow(2, n)];
		int [][] finalTable = new int[(int) Math.pow(2, n)][n];
		
		for(int i = 0; i < n; i++) {
			
			int counter = 0;
			
			for(int e = 0; e < (int) Math.pow(2, n); e++) {
				
				int repetitions = (int) Math.pow(2, n-i)/2;
				
				if(counter == repetitions) {
					if(number == 1) {
						number = 0;
					}else {
						number = 1;
					}
					counter = 0;
				}
				counter++;
				table[i][e] = number;
			}
		}
    }
`

# Calcular los resultados de las salidas

En la busqueda de una solución para este algoritmo desde un principio deduje que debía ser un algoritmo recursivo porque debe empezar a evaluar los resultados de las salidas desde el final, es decir desde la última compuerta. A partir de este analisis desarrollé el siguiente algoritmo.

Primero se dessarrollan dos métodos en la clase Model llamados calculateEachIteration y calculate, el comportamiento de estos se detalla en el apartado D) debido a que su comportamiento no influye demasiado en el funcionamiento del algoritmo.
En la clase de las compuertas _Gate_ se crea un método llamado _calculate()_ que tiene un comportamiento recursivo, ya que primero verifica si las entradas _this.getInputs(int)_ que tiene son otras compuertas o proposiciones con valores definidos. Para identificar si una entrada es una proposición o es otra compuerta se utiliza un atributo en las compuertas llamado _value_ que en caso de ser compuerta vale 3 y en caso contrario 1 o 0.

### En caso de ser proposiciones con valores definidos (value == 3):

Se tienen dos variables que almacenarán la cantidad de trues y falses que tiene cada compuerta _cantTrues_ , _cantFalses_.

Se hacen una serie de if que identificarán el tipo de la compuerta _GateType_, y realizaran el cálculo necesario según su tipo _GateType_ y _cantTrues_ _cantFalses_:

`

    if(this.type == GateType.AND) {

	    if(this.inputs.get(i).getValue() == 0) {

		   return 0;

	    }

    }
`

_Este trozo de código solo es de ejemplo y muestra que si la compuerta es de tipo AND, basta con que tenga un 0 de entrada para que su resultado sea 0, de esta manera si no encontrará un 0 en sus entradas significa que todas sus entradas son 1s y devolverá 1. (Este comportamiento es el mismo para todos los tipos de compuertas, solo se cambia como evaluan su resultado)_

### En caso de tener otras compuertas como entrada (_value_ == 3):

En este caso es que se aplica la recursividad ya que nuevamente se captura con if el tipo de la compuerta _GateType_ y se el método se llama recursivamente a sí mismo para obtener el resultado de sus entradas, luego este resultado se analiza según el tipo de compuerta, aplicando el mismo concepto utilizado en el caso de que fueran proposiciones, (si es un AND y tiene un 0 como entrada su salida será 0 y de lo contrario será 1).

`      
      
      if(this.type == GateType.AND) {

	    if(inputs.get(i).calculate() == 0) {

		   return 0;

	    }

      }  
    
`

# Borrado de compuertas y lineas

Para el borrado de compuertas se agrega un botón a la interfaz que al ser clickeado activa una bandera _eraser_ que cuando está activada cambia el comportamiento del evento MouseClicked de las labels de las compuertas.

Este nuevo comportamiento consiste en simplemente borrar la compuerta de la lista de compuertas, borrar las labels que muestran la imagen en pantalla de la compuerta y las lineas asociadas a esta compuerta, además también se borra la referencia a esta compuerta de las entradas/salidas de otra compuerta que tuviera una conexión con ella.

# Trazado de lineas y conexión entre compuertas

Para el trazado de lineas se sobreescribe el método _paintComponent(Graphics)_ y se trazan de la siguiente manera:

Cada compuerta tiene en sus entradas y salida un label que tienen un evento _mouseClicked()_ que al ser llamado guarda el punto de coordenadas de ese label _label.getLocation()_ en variables locales _(x1,y1)_ y queda a la espera de clickear sobre otro label (otra salida/entrada) que también guardará sus coordenadas pero en otras variables _(x2,y2)_. Cuando se clickea sobre la segunda compuerta de la conexión se le pasan estos puntos al método _paintComponent()_ y este método traza una linea _drawLine(x1, y1, x2, y2)_ y este se encargará de trazar una linea en el panel desde el punto inicial hasta el punto final. 

También se utiliza el método _setColor(Color)_ junto con _Random_ para trazar las lineas con colores aleatorios.

Dentro del comportamiento de estos eventos también se agrega como referencia la compuerta inicial a la compuerta final, ya sea como entrada o como salida, dependiendo de como se trace la linea.

# Inserción de valores a las entradas

Este algoritmo se realizó de manera sencilla, con un botón en la ventana _Con valores_ que al ser presionado activa una flag que al momento de realizar el cálculo si esta está activada le solicita al usuario que ingrese el valor de las n cantidad de entradas que existen, y se almacenan en un arreglo, posteriormente se busca en la tabla de combinaciones de valores de proposiciones y cuando coinciden marca esta fila en la tabla resultante para que el usuario sea capaz de localizar cual sería el resultado del circuito con los valores que el desea.

# Guardado de circuitos para ser utilizazados después

Para esta caracteristica se utilizan archivos XML en los cuales se guardan todas las compuertas que se encuentran en el panel y se quieren guardar, y también se guardan las lineas. Para guardar estos modelos se debe presionar el botón guardar circuito y para accederlos se debe presionar el botón recuperar circuito. Si el usuario hace click en recuperar circuito se le mostrará un listado de los circuitos disponibles con su nombre respectivo, y al hacer click sobre ellos se ubicaran en el centro del panel pero no se soltarán en esa localización hasta que el usuario de click, de esta manera se evita que se sobrepongan circuitos sobre otros.