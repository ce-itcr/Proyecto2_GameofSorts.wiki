### 1. Lista de features e historias de usuario identificados de la especificación.
#### 1.1. Hisorias de Usuario.
```
1.1.1 Como usuario, deseo que se tenga un personaje con el cual se pueda enfrentar a los dragones enemigos
	Como usuario, deseo poder dispararle a los enemigos
	Como usuario, deseo poder moverme a todas direcciones con el personaje
	Como usuario, deseo poder colisionar con los dragones enemigos
	Como usuario, deseo que el personaje nunca se pare de mover
1.1.2 Como usuario, deseo que salgan oleadas de enemigos
	Como usuario, deseo poder pausar el juego y ver los atributos de los dragones
	Como usuario, deseo que los dragones enemigos disparen
	Como usuario, deseo que los dragones enemigos tengan resistencia, velocidad de recarga, edad y clase
	Como usuario, deseo que los dragones enemigos se ordenen
1.1.3 Como usuario, deseo usar la aplicación con una interfaz gráfica para el juego en la computadora
	Como usuario, deseo poder ver el juego en un estilo side scroller
	Como usuario, deseo poder las vidas que le quedan a mi personaje
	Como usuario, deseo poder ver los controles en una pantalla
	Como usuario, deseo poder a los dragones enemigos en un árbol B


```

### 2. Distribución de historias de usuario por criticalidad y secuencia.
#### 2.1. Historias de usuario por Criticalidad.
```
2.1.1 Alta
	Como usuario, deseo poder dispararle a los enemigos
	Como usuario, deseo poder moverme a todas direcciones con el personaje
	Como usuario, deseo poder colisionar con los dragones enemigos
	Como usuario, deseo que los dragones enemigos disparen
        Como usuario, deseo que los dragones enemigos tengan resistencia, velocidad de recarga, edad y clase
2.1.2 Media
	Como usuario, deseo que el personaje nunca se pare de mover
	Como usuario, deseo poder las vidas que le quedan a mi personaje
        Como usuario, deseo que los dragones enemigos se ordenen
	Como usuario, deseo poder a los dragones enemigos en un árbol B
2.1.3 Baja
        Como usuario, deseo poder pausar el juego y ver los atributos de los dragones
	Como usuario, deseo poder ver el juego en un estilo side scroller
	Como usuario, deseo poder ver los controles en una pantalla

```
#### 2.2. Historias de usuario por Secuencia.
```
2.3.1 Muy a Menudo
	Como usuario, deseo poder dispararle a los enemigos
	Como usuario, deseo poder moverme a todas direcciones con el personaje
	Como usuario, deseo poder colisionar con los dragones enemigos
	Como usuario, deseo que los dragones enemigos disparen
        Como usuario, deseo que los dragones enemigos tengan resistencia, velocidad de recarga, edad y clase
        Como usuario, deseo que los dragones enemigos se ordenen
	Como usuario, deseo poder a los dragones enemigos en un árbol B
	Como usuario, deseo poder las vidas que le quedan a mi personaje
2.3.2 A Menudo
	Como usuario, deseo que el personaje nunca se pare de mover
        Como usuario, deseo poder pausar el juego y ver los atributos de los dragones
2.3.3 Rara Vez
	Como usuario, deseo poder ver el juego en un estilo side scroller
	Como usuario, deseo poder ver los controles en una pantalla

```

### 3. Plan de iteraciones en forma dedesarrollo incremental. 

<a href = ""><img src="http://res.cloudinary.com/dbxmfax2g/image/upload/v1540615180/Plan_de_iteraciones_proyecto_2.png" />



### 4. Descomposición de cada user story en tareas. 
```
Servidor
       Recibir parámetros de dragones
       Retornar xml con la oleada (ir aumentando en 20%)
       Ordenar oleada
       Recibir oleada de dragones sobrevivientes
       LogBack
Cliente
       Jugador:
              Disparo
              Movimiento (teclado)
              Movimiento (control)
       Dragones: Creación de Dragones ()
              Velocidad de recarga de fuego
              1 - 100
              Edad
              1 - 1000
              Resistencia
              1 - 3
              Clase
              Padre
              Hijos
       Visualización de algoritmos y estructuras de datos
              Selection Sort (edad)
              Insertion Sort (velocidad de recarga de fuego)
              Quick Sort (edad)
              Binary Tree (familias)
              AVL(edades)
       Información de juego
              Impresión en pantalla de algoritmo actual
              Impresión en pantalla de estado de dragones
              Animación del árbol de dragones
       LogBack

```

### 5. Asignación de tareas a cada miembro del equipo. 
Para más información, diríjase a: [Asignación de Tareas](https://github.com/CE1103/Proyecto2_GameofSorts/projects/2)

<p align="center">
<img src="https://res.cloudinary.com/dek4evg4t/image/upload/v1540061982/gos_logo2.png" width="200"/>
</p>
