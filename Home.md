Welcome to the Carpooling_Projecto wiki!

a. Breve descripción del problema 
Una empresa está desarrollando una aplicación móvil para abordar el problema de disponibilidad de espacios de estacionamiento en su sede central. El objetivo principal de esta aplicación es fomentar el carpooling entre sus empleados, reduciendo así el número de vehículos en el recinto. Esta aplicación permitirá a los empleados que dispongan de un vehículo indicar si tienen espacios libres para compartir, mientras que aquellos empleados que necesiten transporte podrán registrar su solicitud. Con esta información, el sistema realizará dos funciones principales:
-	Identificar empleados en la misma ruta: La aplicación determinará qué empleados estarán en la ruta del empleado-conductor para que pueda recogerlos en su trayecto hacia la empresa.
-	Selección de pasajeros y optimización de la ruta: El conductor podrá seleccionar los pasajeros que llevará, utilizando la información proporcionada. El sistema calculará la mejor ruta para recoger a estos empleados y llegar eficientemente a la empresa.
-	Como parte del proyecto, la empresa ha solicitado la creación de un prototipo que simule el funcionamiento de esta aplicación. El propósito es validar aspectos de usabilidad con los empleados, permitiendo así obtener retroalimentación valiosa para mejorar la versión final del producto.

b. Descripción de las estructuras de datos desarrolladas. 
La estructura de grafo en programación es una representación de datos que utiliza nodos (también llamados vértices) conectados entre sí mediante enlaces llamados aristas. Esta estructura es útil para modelar relaciones entre elementos, donde los nodos representan entidades y las aristas indican conexiones o relaciones entre ellas. Un grafo se puede utilizar para resolver una variedad de problemas y es fundamental en algoritmos de búsqueda, redes, sistemas de información geográfica, entre otros campos.

Características de la estructura de grafo:
-	Nodos/Vértices: Son los elementos individuales del grafo. Cada nodo puede representar un objeto, una ubicación o cualquier entidad que se desee modelar.
-	Aristas/Enlaces: Son las conexiones entre los nodos. Las aristas pueden ser dirigidas (unidireccionales) o no dirigidas (bidireccionales). Las aristas dirigidas tienen una dirección específica, mientras que las no dirigidas no tienen una dirección definida.
-	Grafo dirigido y no dirigido: En un grafo dirigido, las aristas tienen una dirección específica, es decir, se puede ir de un nodo A a un nodo B, pero no necesariamente de B a A. En un grafo no dirigido, las conexiones son bidireccionales y se puede ir y venir entre nodos.
-	Ciclos: Un ciclo es una secuencia de nodos en la que el primer nodo es también el último, formando un bucle. En algunos casos, como en los grafos dirigidos, puede permitirse tener ciclos, mientras que, en otros casos, como los árboles, se evitan los ciclos.
-	Ponderación: En algunos casos, los grafos pueden tener aristas ponderadas, lo que significa que las aristas tienen un valor asociado que representa algún tipo de peso o costo entre los nodos que conectan.
-	Representación: Los grafos pueden ser representados de diversas formas, como matrices de adyacencia, listas de adyacencia o mediante objetos y referencias en programación.


c. Descripción de los algoritmos desarrollados.

Algoritmo de Dijkstra para Identificar Empleados en la Misma Ruta:
El Algoritmo de Dijkstra es una técnica ampliamente utilizada para encontrar la ruta más corta entre dos nodos en un grafo ponderado. En este caso específico, el grafo representa las conexiones entre los empleados y sus ubicaciones. El proceso se inicia desde el empleado-conductor y calcula la distancia mínima a todos los demás empleados y ubicaciones.

Paso a paso:
-	Inicialización: Se asignan distancias infinitas a todos los nodos, excepto al nodo de inicio (empleado-conductor), cuya distancia se establece en cero.
-	Exploración de Vecinos: Se exploran los nodos vecinos del nodo actual, ajustando las distancias si se encuentra una ruta más corta.
-	Selección del Nodo más Cercano: Se elige el nodo con la distancia mínima como el próximo nodo actual y se repite el proceso hasta que todos los nodos se han explorado.
-	Al finalizar el algoritmo, se obtiene la distancia mínima desde el empleado-conductor a cada empleado y ubicación en el grafo.

Algoritmo de Selección de Pasajeros y Optimización de Ruta:
Este algoritmo se basa en la información obtenida del grafo y la identificación de empleados en la misma ruta mediante el algoritmo de Dijkstra. El objetivo es seleccionar pasajeros de manera eficiente y optimizar la ruta del conductor, teniendo en cuenta diversos factores.

Selección de Pasajeros:
-	Filtrado de Posibles Pasajeros: Utilizando la información de distancias mínimas, se identifican los empleados y ubicaciones que están en la ruta óptima del conductor.
-	Consideración de Factores: El algoritmo tiene en cuenta la disponibilidad de espacios en el vehículo, las preferencias de recogida y destinos de los empleados.
Optimización de Ruta:

-	Generación de Secuencia Óptima: Se determina la mejor secuencia de recogida de pasajeros que minimiza la distancia total recorrida por el conductor.
-	Ajuste Dinámico: La ruta se ajusta dinámicamente según las condiciones en tiempo real, como el tráfico o cambios en la disponibilidad de los empleados.
