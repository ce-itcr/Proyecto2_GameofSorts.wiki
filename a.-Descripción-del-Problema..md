<p align="center">
<img src="https://res.cloudinary.com/dek4evg4t/image/upload/v1540058798/gos_logo.png" width="350"/>
</p>

Game of Sorts es un proyecto referente al Curso de _Algoritmos y Estructuras de Datos I del ITCR_ por parte de la Carrera de _Ingeniería en Computadores_. GoS, de ahora en adelante, es un juego **side scroller**. El jugador maneja a un caballero medieval montado en un grifo que vuela durante todo el juego. El grifo se puede mover hacia **cualquier dirección**, pero el juego avanza 
únicamente hacia la derecha. Al presionar un botón, el grifo escupe fuego que puede utilizarse para atacar a los enemigos.

Los enemigos son oleadas de dragones pequeños. Los dragones lanzan fuego hacia la izquierda tratando de derribar al caballero. Los dragones avanzan hacia la izquierda. Si más de **3 dragones logran esquivar** al caballero, **el jugador pierde la partida**. Los dragones tienen diferentes características. Es posible **darle click a un dragón** y ver en una 
esquina, sus características: _Nombre, generado aleatoriamente, Velocidad de Recarga, Edad, Resistencia, Clase, sea comandante, capitanes o bien, infantería, Padre del dragón seleccionado._

Cuando el jugador derriba a un dragón, la oleada cambia de alineación: 

    ● Inicialmente aparecen en completo desorden.
    ● Selection sort según edad (aleatoriamente de menor a mayor o viceversa). 
    ● Insertion sort por velocidad (aleatoriamente de menor a mayor o viceversa). 
    ● Quick Sort por edad (aleatoriamente de menor a mayor o viceversa). 
    ● Arbol binario por familias. Visualmente se debe ver la alineación de los dragones como un 
      árbol. Si el padre de uno o más dragones mueren, se les busca un reemplazo.  
    ● Árbol AVL por edades.

GoS juego es cliente servidor. El único propósito del servidor es **generar y ordenar las oleadas**. Además, GoS Cliente tiene un **log de eventos** que muestra todo lo que está ocurriendo. De igual forma el server, tiene un log de eventos **(en la consola del server)** que muestra todos los ordenamientos resultantes  y toda la actividad del mismo.



