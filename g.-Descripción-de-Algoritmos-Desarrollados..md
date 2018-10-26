### Selection Sort.
Se implementó el algoritmo de ordenamiento **SelectionSort** en el servidor con el fin de mantener un orden en las oleadas de enemigos, según su edad, resistencia y velocidad de recarga, que son mostrados en pantalla con el fin de atacar al jugador y finalizar de esta forma la partida.
Este algoritmo se encuentra almacenado en el código del servidor y es llamado por medio de un método que se encuentra en el código del cliente.

### Insertion Sort.
Se implementó el algoritmo de ordenamiento **InsertionSort** en el servidor con el fin de mantener un orden en las oleadas de enemigos, según su edad, resistencia y velocidad de recarga, que son mostrados en pantalla con el fin de atacar al jugador y finalizar de esta forma la partida.
Este algoritmo se encuentra almacenado en el código del servidor y es llamado por medio de un método que se encuentra en el código del cliente.

### Quick Sort.
Se implementó el algoritmo de ordenamiento **QuickSort** en el servidor con el fin de mantener un orden en las oleadas de enemigos, según su edad, resistencia y velocidad de recarga, que son mostrados en pantalla con el fin de atacar al jugador y finalizar de esta forma la partida.
Este algoritmo se encuentra almacenado en el código del servidor y es llamado por medio de un método que se encuentra en el código del cliente.

### Main Movement.
Se creó un algoritmo que controla el movimiento principal de todos los elementos en la pantalla. Funciona como un **Thread** que realiza iteraciones mientras que existan enemigos. Su funcionamiento se divide en dos áreas principales, aumentar un contador que determina cuándo los enemigos van a disparar al jugador, y aumentar otro contador que determina el cambio de animaciones en el jugador y el resto de objetos mostrados en pantalla.

### Enemy Bullet Animation.
Una vez que el contador explicado en **Main Movement** que determina el disparo de los enemigos supera el atributo de cada enemigo llamado "rechargeSpeed", establecido de manera aleatoria, inicia la animación de disparo. A la hora de crear la bala se define un número entero aleatorio que va desde -1 hasta 1, este valor determina el ángulo de inclinación sobre el eje y en el que será lanzado el disparo.

### Collision Enemies.
Se diseñó un método llamado **getDistance**, que recibe como parámetros la posición en los ejes **"x"** y  **"y"** de los dos objetos que se quieren comparar. Funciona igual que la fórmula de distancia entre puntos de un plano cartesiano. Las colisiones funcionan comparando el valor obtenido de este método con la suma de el radio de la imagen de los dos objetos a los que se desea verificar si han colisionado. Si la suma de los radios es mayor, existe colisión.

### Check If Enemies Escape.
Se recorre la totalidad de los enemigos, y se verifica si su posición en **"y"** es menor a 0, si esto ocurre el jugador perderá una vida y el enemigo habrá escapado.

### Pause Manager.
Dentro de la clase **KeyListeners**, en el método **handle** se define que al presionar la tecla **"P"**, el gameLoop definido en la clase **GameViewManager** se detendrá. Al suceder esto, se reproducirá un sonido perteneciente a la clase **MusicPlayer** que indica que el juego se ha pausado. Adicionalmente, la música de fondo disminuirá su volumen. El juego retomará su gameLoop al presionar nuevamente la tecla **"P"**, y la música de fondo retomará su volumen inicial.

<p align="center">
<img src="https://res.cloudinary.com/dek4evg4t/image/upload/v1540061982/gos_logo2.png" width="200"/>
</p>
