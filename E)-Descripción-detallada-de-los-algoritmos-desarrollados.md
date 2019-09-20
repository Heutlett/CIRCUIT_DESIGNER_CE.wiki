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

De esta manera desarrollé el siguiente algoritmo (las cursivas hacen referencia al nombre de los datos según el código que se muestra en la parte inferior):

Se crea un método que recibe las n cantidad de proposiciones iniciales que conformarán la tabla. Se crea una matriz _table_ en la cual las columnas son las entradas y las filas serían las distintas combinaciones de valores que pueden tomar las proposiciones. Para llenar esta tabla con combinaciones diferentes en cada fila se utilizan dos for (for anidado) para ir llenando todos los espacios de la matriz. Se tiene una variable _number_ que tendrá el valor que se insertará en cada campo de la fila (sea 1/0) e irá cambiando a medida que se cumplen la cantidad de (2^n-i)/2 _repetitions_ repeticiones. Para controlar cuando se llega a la cantidad de repeticiones de (2^n-i)/2 _repetitions_ se utiliza un contador _counter_ que irá incrementando hasta llegar a (2^n-i)/2 _repetitions_ , al llegar a esa cifra cambiará el valor de la variable _number_ que guarda el número que se ingresará (1 a 0 or 0 a 1) y el contador _counter_ volverá a ser 0.

`**Código:**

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

# Borrado de compuertas y lineas

# Conexión entre compuertas

# Trazado de lineas

# Inserción de valores a las entradas