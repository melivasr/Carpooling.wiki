**###Breve Descripción del problema### **
La aplicación Carpooling se crea con el objetivo de mejorar la eficiencia en los parqueos de empresas o negocios

La aplicación permitirá a los empleados que cuentan con un vehículo propio coordinar viajes con compañeros de trabajo, esto indicando rutas optimas para pasar por ellos. Y a los empleados que requieren transporte registrar sus datos para facilitar el vieja. El sistema funcionara atreves de rutas optimizadas para el tiempo de llegada a la empresa y mediante un sistema de amigos para preferencia de los empleados

La aplicación cuenta con dos versiones una para el conductor con funciones como:
* Registro e inicio de sesión
* Añadir amigos y ver la relación de amistad
* Mostrar la ruta optima según los requerimientos de tiempo de o recoger amigos
* Tiempo estimado de llegada
* Calificar a los empleados viajeros y ver su calificación como conductor

Y la versión para el viajero con funciones como:
* Indicar cuando requiere transporte
* Registro e inicio de sesión
* Ver la relación de amistad con conductores

* Ver la ruta que sigue el conductor
* Calificar a los conductores y ver su calificación como viajero

Estas dos versiones se conectaran atreves de un [Servidor](https://github.com/melivasr/CarpoolingServer)(REST API) que se encarga de gestionar los viajes y los usuarios usando un Grafo, además de mostrar a los conductores con más viajes realizados.

* #Descripcion de estructuras de datos desarrolladas

Un grafo es una estructura matemática que consiste en un conjunto de puntos (vértices o nodos) unidos por líneas (aristas o arcos),en este caso las aristas representan la distancias que hay entre diferentes ubicaciones y pueden ser diferentes de ida y vuelta por lo se usa un grafo dirigido. Los grafos se utilizan para representar relaciones entre elementos, en este caso:
1. Las conexiones entre ciudades en un mapa
2. Las relaciones entre amigos en una red social

* #Descripcion de los algoritmos desarrollados

El ordenamiento por inserción es un algoritmo de ordenamiento sencillo que funciona comparando elementos adyacentes y moviéndolos a la posición correcta. El algoritmo comienza comparando el primer elemento de la lista con el segundo elemento. Si el primer elemento es mayor que el segundo elemento, el primer elemento se intercambia con el segundo elemento. Luego, el algoritmo compara el segundo elemento con el tercer elemento, y así sucesivamente. El algoritmo continúa hasta que se haya ordenado toda la lista.

Estudiantes:Kendall Fernández , Melissa Vásquez, Jefferson Arias, Ernesto Zawadzki


