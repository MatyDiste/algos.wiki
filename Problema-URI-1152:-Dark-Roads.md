# Explicación del código de resolución de Dark Roads
## Explicación general de la resolución
Consideramos a las esquinas como "nodos" de un grafo, y a las calles como "aristas" ponderadas por su longitud. Sabiendo que el grafo es conexo (asegurado en el problema), sabemos que el camino mínimo que conecta a todas las esquinas es el árbol de cobertura mínimo, podemos resolverlo con el algoritmo Prim o Kruskal, pero Prim tiene complejidad más alta, así que elegí Kruskal.
Como lo que pide el problema es lo que "se ahorraría la ciudad" si dejamos solamente los caminos del ACM, mientras cargamos el grafo podemos ir acumulando el peso de todos los arcos, y a esto restarle el peso de los arcos que quedan (que kruskal puede acumular mientras resuelve).

***

### Estructuras
**UNIONFIND**
* vector de int : f

  Este vector contiene el padre de cada nodo
* vector de int : setSize

Este vector contiene el tamaño de los bosques
* int : cantSets

Cuenta la cantidad de bosques actuales, al principio es igual a la cantidad de nodos del grafo
* void init(int n)

Función que inicializa los valores de UnionFind segun n (cantidad de nodos)
* int comp(int x)

Funcion recursiva de complejidad constante que resuelve los padres de los nodos.
Si x no tiene padres, devuelve x, sino hace que el padre de x sea el padre de su padre. De esta forma, los nodos que estén en un mismo bosque tienen el mismo padre.
* bool join(int i, int j)

Funcion que junta los árboles de i y j (si ya estaban juntos devuelve true).
Si i y j no son del mismo bosque, reduzco la cantidad de bosques, al tamaño del bosque de j le sumo el tamaño del bosque de i, el tamaño del bosque de i es el nuevo tamaño del bosque de j, y el padre del nodo padre del bosque de i va a ser el nodo padre del bosque de j

**AR**
Arco

* int a : Desde
* int b : Hasta
* int w : Peso
* bool operator< (const Ar& a, const Ar &b) : Devuelve true si el arco a tiene menor peso que el arco b

### Globales
* vector de arcos E : Todos los arcos del grafo
* int n : cantidad de nodos
* UnionFind uf

***

### Funciones

* long long kruskal()

Funcion Kruskal.
Ordena las aristas de menor a mayor e inicializa el UnionFind. Luego por todos los elementos del vector de arcos, compara si del arco menor sin procesar, su origen esta en bosque diferente al bosque de llegada, y si es así, los une y acumula el coste del arco.

* int main()

Mientras la cantidad de esquinas y de calles sea diferente de 0 (osea mientras haya input para procesar) va a procesar las entradas. Inicializa el peso total de todas las calles, n, y el vector E, y por cada Calle lee el input y lo almacena en el vector de arcos. Luego crea la variable ahorrado y almacena el valor total que devuelve kruskal (que es la sumatoria de los pesos de los arcos del ACM) e imprime la diferencia entre el total y lo ahorrado (el nombre de la variable ahorrado está mal, deberia llamarse pesoACM).









