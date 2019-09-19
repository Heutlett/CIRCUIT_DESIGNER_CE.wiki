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

# Calcular los resultados de las salidas

# Borrado de compuertas y lineas

# Conexión entre compuertas

# Trazado de lineas

# Inserción de valores a las entradas