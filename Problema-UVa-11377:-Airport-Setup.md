# Explicación del código de resolución de Airport Setup
## Explicación general de la resolución
Consideramos a las ciudades como "nodos" de un grafo, y a las posibles rutas como "aristas" ponderadas, de peso 0 si la arista llega a un nodo con aeropuerto, y de peso 1 si no es así. Tenemos que encontrar la mínima cantidad de aeropuertos que deben construirse para llegar desde una ciudad hasta otra, que se resuelve encontrando el camino mínimo desde una ciudad a otra. Como son varias preguntas (pero no mas de 50), se podría resolver con el algoritmo Floyd, que devuelve la distancia mínima entre cualquier par de nodos, pero tiene complejidad muy alta, por lo tanto elegí que cada vez que me pregunten por primera vez desde algun nodo que no procesé todavia, conseguir las distancias mínimas desde ese nodo a todos los demás.

***
### Globales
* vector de pares de enteros grafo[MAXNODOS] : arreglo de vectores de pares, siendo el i-esimo elemento del arreglo un vector que son los arcos salientes desde i hasta par.second
* int cantNodos : cantidad de ciudades
* int cantConex : cantidad de conexiones entre ciudades
* in cantAero : cantidad de ciudades con aeropuerto

***

### Funciones

* void dijkstra(int desde, vector<int> &dist)

Empieza creando una cola con prioridad de pares de enteros, que se almacena en un vector, y el orden es de menor a mayor. De esta forma, se pueden almacenar los arcos (son pares de enteros de forma [peso, nodoLlegada]) que se vayan encontrando, y que en el tope quede el de menor peso.

A la cola se le agrega un arco auxiliar de peso 0 y de llegada el nodo 'desde'.

Al vector de distancias (dist, que es el vector de distancias desde el nodo 'desde' para el resto de nodos) se le agrega que la distancia hasta el nodo actual es 0.

Ahora se empieza a procesar mientras que la cola tenga arcos que no hemos procesado:

-tomamos el arco de menor peso en la variable 'par' y lo sacamos de la cola,

-por cada arco saliente de el nodo al que llega el arco 'par':

--si la distancia hasta el nodo 'par.second' + el peso del arco saliente de 'par.second'

--hasta otro nodo es MENOR que la menor distancia registrada hasta ese nodo hasta este momento

---entonces registramos esa nueva distancia menor en el vector de distancias,

--- y metemos en la cola el par [nuevaDistancia ,  nodo]

Y luego de haber hecho esto, la funcion habrá terminado y el vector dist tendrá todas las distancias mínimas desde 'desde' hasta cualquier otro nodo.

* void limpiar_grafo()

Limpia cada vector del arreglo grafo[MAXNODOS]

* int main()

Leo la cantidad de casos, creo un mapa de int con vector<int> (que, si ya creé el vector de distancias mínimas para el nodo i, entonces en 'caminosDesde[i]' va a estar ese vector), y entro en un for desde 0 hasta la cantidad de casos.

Lo primero que hago es inicializar todo: limpio el grafo, limpio 'caminosDesde', creo un vector de booleanos 'tieneAero' (almacena si el nodo i tiene aeropuerto), y leo 'cantNodos', 'cantConex', y 'cantAero'.

Leo despues qué ciudades tiene aeropuerto y los almaceno.

Leo las posibles conexiones entre ciudades y las almaceno.

Y por último leo la cantidad de preguntas y las preguntas. 
Si el nodo de llegada y salida son iguales imprimo 0 (no se necesitan aeropuertos), sino:

-creo un int 'masuno' igual a 0 (si el nodo de salida no tiene aeropuerto, es 1)

-si en el mapa 'caminosDesde' no tengo el vector de distancias mínimas para el nodo 'desde':

--//significa que nunca me preguntaron desde ese nodo

--creo el vector distancia para el nodo 'desde' y lo lleno de INFINITO

--llamo a dijkstra con ese nodo y el vector por referencia

--y guardo el vector distancias en el mapa

-Si se pudo llegar al nodo 'hasta' entonces lo imprimo

-Sino, imprimo -1












