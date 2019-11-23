# Explicación del código de resolución de Dark Roads
## Explicación general de la resolución
Consideramos a las celdas como "nodos" de un grafo, y entre dos celdas consecutivas (sin barrera de por medio) están conectadas por "aristas" no ponderadas. Debemos encontrar la cantidad mínima de barras que hay que girar para que el grafo quede conexo.
Buscando propiedades del problema, descubrimos que si encontramos una 'caja' cerrada hecha por barras, entonces el grafo no es conexo, entonces hay que mover alguna de las barras para 'abrir la caja'. También podemos ver que si encontramos una caja, moviendo una sola de las barreras que las componen, además de conectar todos los nodos internos, no generarían de ninguna forma otras cajas.
Con esta información, podemos concluir que la mínima cantidad de barras que hay que girar para que el grafo quede conexo, es la cantidad de 'cajas' que encontremos, o dicho de otra manera, la cantidad de bosques que encontremos.
Podemos aplicar el algoritmo DFS o BFS con nodos que no se hayan descubierto en pasadas anteriores del algoritmo, y la cantidad de veces que lo hagamos es la cantidad de bosques que tiene el grafo.

//Tuve que legir el algoritmo BFS porque el algoritmo recursivo DFS que 

//implementé excedía el stack
***

### Estructuras
**GRAFO**
* matriz de enteros 'arcos' : el elemento arcos[i] es el vector de los arcos salientes de i, y el elemento arcos[i][j] es el nodo de llegada del j-ésimo arco saliente de i. La numeración de los nodos empieza en 0 en el nodo [0][0], aumentando 1 de izquierda a derecha, de arriba a abajo.
* int cantNodos : cantidad de nodos del grafo.

### Globales
* Grafo 'grafo'
* vector de booleanos 'descubiertos' : nodos que han sido descubiertos por el algoritmo bfs

***

### Funciones

* void bfs(int start)

Se crea la cola de enteros para procesamiento. Se mete en la cola el nodo 'start', y se pone el nodo 'start' como descubierto (el vector 'descubiertos' está inicializado con false).

Mientras la cola tenga elementos para procesar:

-Copiamos el primer elemento de la cola (en 'nodo') y lo sacamos

-Por cada arco saliente de 'nodo':

--Si no se descubrió el nodo al que llega el arco saliente de 'nodo':

---Agrego este nodo a la cola de procesamiento

---y lo pongo como descubierto

De esta forma procesamos una sola vez a todos los nodos que se pueden llegar desde 'start'

* int main()

Mientras haya casos de prueba procesamos

Tomamos el número N, y calculamos que la cantidad de filas que vamos a leer es 2N-1 y la cantidad de columnas por fila es N.

Inicialzamos 'grafos' y 'descubiertos' sabiendo que la cantidad de nodos va a ser 4N^2 + 2N.

Leemos los elementos de la matriz de barras. Por cada elemento que leemos vamos cargando las aristas que no se bloquean por la barra en esa posición:
-Se calcula las coordenadas de las barras que se cargan

-Se calcula los número de nodos que rodean al centro de la barra (nodoAct es el nodo arriba-izquierda del centro de la barra, nodoDer es el nodo arriba-derecha del centro, nodoAb es el nodo abajo-izquierda, y nodoAbder es el nodo abajo-derecha).

-Si la barra está en horizontal:

--Se conectan los nodos 'nodoAct' con 'nodoDer', y 'nodoAb' con 'nodoAbder'

-Si la barra está en vertical:

--Se conectan los nodos 'nodoAct' con 'nodoAb', y 'nodoDer' con 'nodoAbder'

Como existen pares de nodos a los bordes del grafo que siempre quedan conectados, los conectamos (con una complicada función y un poco de matemática).

Ya está el grafo conectado, ahora exploramos el grafo desde el nodo 0, y establecemos que la cantidad de bosques que quedan son 0. Mientras queden nodos sin explorar, los exploramos, y por cada exploración nueva que hagamos, acumulamos 1 en el contador.

Mostramos la cantidad de bosques-1 ('cantCerrado').

Y finalmente limpiamos el grafo y el vector 'descubiertos' para la proxima pasada.







