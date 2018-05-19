* ## Algoritmo de Dijsktra  
 El algoritmo de Dijkstra, también llamado algoritmo de caminos mínimos, es un algoritmo para la determinación del camino más corto, dado un vértice origen, hacia el resto de los vértices en un _**grafo ponderado**_. 
  
  **Fuente:**[Wikipedia](https://es.wikipedia.org/wiki/Algoritmo_de_Dijkstra)  
  
* ## Algoritmo de Floyd-Warshall  
  
  * ### Algoritmo de Warshall  
  El algoritmo de Warshall trabaja con una matriz booleana. A partir de una tabla inicial compuesta de 0`s (no hay correspondencia inicial en el grafo) y 1's (hay una correspondencia, llamase “flecha”, entre nodos), obtiene una nueva matriz denominada “Matriz de Clausura Transitiva” en la que se muestran todas las posibles uniones entre nodos, directa o indirectamente. Es decir, si de “A” a “B” no hay una “flecha”, es posible que si haya de “A” a “C” y luego de “C” a “B”. Luego, este resultado se vera volcado en la matriz final.   
  
  **Fuente:**[Wikipedia](https://es.wikipedia.org/wiki/Algoritmo_de_Floyd-Warshall#El_algoritmo_de_Warshall)  
  
  * ### Algoritmo de Floyd  
  El algoritmo de Floyd es muy similar, pero trabaja con grafos ponderados. Es decir, el valor de la “flecha” que representamos en la matriz puede ser cualquier entero o infinito. Infinito marca que no existe unión entre los nodos. Esta vez, el resultado será una matriz donde estarán representadas las distancias mínimas entre nodos, seleccionando los caminos más convenientes según su ponderación (“peso”). Por ejemplo, si de “A” a “B” hay 36 (km), pero de “A” a “C” hay 2(km) y de “C” a “B” hay 10 (km), el algoritmo nos devolverá finalmente que de “A” a “B” hay 12 (km).  
  
  **Fuente:**[Wikipedia](https://es.wikipedia.org/wiki/Algoritmo_de_Floyd-Warshall#El_algoritmo_de_Floyd)