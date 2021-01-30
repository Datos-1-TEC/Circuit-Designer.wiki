## Lista simplemente enlazada
Esta estructura de datos permite agregar un set de objetos importantes en el programa, por ejemplo, las resistencias en el circuito eléctrico creado que posteriormente son utilizadas para ordenar sus nombres en orden descendente y ascendente y mostrarlas cuando un usuario así lo desee desde el modo simulación del programa.
Se implementan los métodos: `append(data)` para agregar los nodos al final de la lista; `insert(data)` para agregar nodos al inicio de la lista; `index(i)` para buscar el nodo en la posición i de la lista, `clear()` para vaciar toda la lista y `delete(data)` para eliminar un dato específico en la lista. 

## Grafo 
Esta estructura de datos no lineal que se utiliza para modelar situaciones de la vida real en diversos ámbitos desde sociología hasta ingeniería eléctrica.
Consta de un conjunto de vértices V y un conjunto de aristas A, donde cada arista une un vértice con otro. Formalmente un  grafo G = {V, A}, donde cada arista es un par de elementos (vi, vj) que representan los vértices que une.
En este proyecto se solicitó implementar un grafo para representar un circuito eléctrico diseñado desde una _UI_, por lo cual se crearon las clases:
`Node`: objeto que representa un vértice del grafo
`Graph`: objeto que representa un grafo obtenido de un circuito eléctrico pasivo