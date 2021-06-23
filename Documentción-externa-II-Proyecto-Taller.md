Documentación externa II Proyecto Taller de Programación 
I Semestre 2021 
Marianna Méndez -2021142221
Li Hao Allan Chen Liang-2019049482

Como parte del desarrollo del curso se creó un juego en Python con la biblioteca de Tkinter para la interfaz gráfica, este se basó en una temática espacial inspirada en las famosas películas de Star Wars. El presente documento tiene como objetivo explicar el proceso del proyecto, las partes más importantes del código, resultados y recomendaciones. 

El juego cuenta con tres niveles los cuales aumentan de dificultad conforme el jugador avanza en la partida. siendo el primero el más fácil y el tercero el más difícil. Este proyecto está basado en los conceptos de Programación Orientada a Objetos, o mejor conocida como POO por sus siglas en inglés, la cual es un diseño que da soluciones  basadas en la vida real; ya que se crean objetos con características y funciones específicas.
A diferencia de la programación lineal, todo se puede conectar jerárquicamente. Es más eficiente porque se puede reutilizar código y solamente definir nuevos métodos o anular algunos métodos existentes. Con base en este concepto de herencia, los objetos con características similares se pueden agrupar para su uso en diferentes partes del programa. 

El objetivo del videojuego en este caso es permitir al usuario interactuar con el programa a través de varios comandos o movimientos del teclado y que a la vez sea entretenido y retador para el jugador. La estructura del código fue basada en la POO por lo que en las secciones más importantes del código se muestra la división de las clases, métodos y funciones implementadas para que en la interfaz gráfica el usuario pueda interactuar de forma adecuada. 
La estructura se muestra a continuación: 

Figura 1: ![](https://github.com/AllanChen03/Proyecto2/blob/4c5e3ca92bb60013d5ac611d3ec181f1616287d8/Figura%201.png)

Figura 1.1: ![](https://github.com/AllanChen03/Proyecto2/blob/4c5e3ca92bb60013d5ac611d3ec181f1616287d8/Figura%201.1.png)

La figura 1 muestra el código de la pantalla principal, donde se cargan las imágenes del fondo de la pantalla, detalles estéticos de acuerdo con la temática de Star Wars, el logo del juego, la entrada para escribir el nombre del jugador, botones para acceder a las pantallas secundarias, elegir el nivel e iniciar el juego. Se utilizó el método de “load_image” para cargar las imágenes como labels y poder movilizarlas o ubicarlas en el canvas. Esto con un path previamente establecido para poder acceder a estas desde una misma carpeta. Esta interfaz se muestra en la figura 1.1.
La pantalla principal es una de las clases más importantes del juego ya que de esta se accede a todas las otras secciones, es lo que le permite al jugador tener la primera interacción con la interfaz y hacerle saber la temática de este. Esta interacción se hizo mediante funciones simples para que al dar click en un botón se abran la nueva pantalla. 

Figura 2: ![](https://github.com/AllanChen03/Proyecto2/blob/4c5e3ca92bb60013d5ac611d3ec181f1616287d8/Figura%202.png) 

La figura 2 muestra la segunda clase del código, el juego. En esta se encuentran los enemigos y el jugador dependiendo del nivel en el que esté. Siguiendo los conceptos de la POO solamente se hizo una clase que abarca todos los niveles. Como se puede ver se cargaron las imágenes que representan los enemigos y el jugador mediante el mismo método anterior, los labels globales del nombre, vida y tiempo. Se muestra la interfaz gráfica de los niveles en la Figura 2.1 (primer nivel), Figura 2.2 (segundo nivel) y Figura 2.3 (tercer nivel). 

Figura 2.1: ![](https://github.com/AllanChen03/Proyecto2/blob/4c5e3ca92bb60013d5ac611d3ec181f1616287d8/Figura%202.1.png)

Figura 2.2: ![](https://github.com/AllanChen03/Proyecto2/blob/4c5e3ca92bb60013d5ac611d3ec181f1616287d8/Figura%202.2.png)

Figura 2.3: ![](https://github.com/AllanChen03/Proyecto2/blob/4c5e3ca92bb60013d5ac611d3ec181f1616287d8/Figura%202.3.png)

Como se observa, conforme avanza e nivel la dificultad aumenta ya que hay más enemigos que esquivar y la rapidez del movimiento aleatorio de estos aumenta. 

Figura 3: ![](https://github.com/AllanChen03/Proyecto2/blob/4c5e3ca92bb60013d5ac611d3ec181f1616287d8/Figura%203.png)

En la figura 3 se muestra la función creada para inicializar el juego, dependiendo del nivel que el usuario haya elegido en la pantalla principal la pantalla del juego va a cambiar. Si el valor fue 1 entonces va a iniciar en el primer nivel con menor dificultad. En este al poner al enemigo como una lista de elementos, cuando se inicia el juego la función llama a la clase del Enemigo para que se muestre los enemigos determinados para el nivel y se van acumulando si pasa de nivel. Esto quiere decir que conforme avanza de nivel la dificultad aumenta y el jugador debe de esquivar mayor cantidad de enemigos para poder ganar. 
En el caso de las colisiones, se hizo una función que verifica si la nave del jugador toca alguno de los límites de los enemigos se resta una vida. Como los enemigos se mueven con movimientos aleatorios para verificar la colisión se hace con el posicionamiento que tengan los labels en el plano x o y del canvas en el momento con el .get que se va actualizando. El código se muestra en la figura 4. 

Figura 4: ![](https://github.com/AllanChen03/Proyecto2/blob/4c5e3ca92bb60013d5ac611d3ec181f1616287d8/Figura%204.png)

De la misma forma como con la clase del juego se hizo una clase para el enemigo y la nave. En el caso de la nave se posicionó la imagen como un label en el canvas para poder crear funciones que adjunten o relaciones el movimiento de esta con las flechas del teclado. Como se muestra en la figura 5: 

Figura 5: ![](https://github.com/AllanChen03/Proyecto2/blob/4c5e3ca92bb60013d5ac611d3ec181f1616287d8/Figura%205.png)

Se hizo una función para cada movimiento: derecha, izquierda, arriba y abajo. En cada una de ellas se cargó una imagen distinta ya que se quería que por ejemplo, al mover la nave de derecha a izquierda se notara que iba en esa dirección. Por lo tanto se editaron las imágenes y se cargaron por separado para darle esa sensación al jugador. Se hizo mediante el .bind que permite mover y relacionar un objeto con el teclado. 
                           
Figura 6: ![](https://github.com/AllanChen03/Proyecto2/blob/4c5e3ca92bb60013d5ac611d3ec181f1616287d8/Figura%206.png)

Figura 7: ![](https://github.com/AllanChen03/Proyecto2/blob/4c5e3ca92bb60013d5ac611d3ec181f1616287d8/Figura%207.png)

Las figuras 6 y 7  muestran secciones importantes de la clase del Enemigo, en la primera figura se muestra la función que obtiene  la posición de los enemigos para que se pueda hacer la colisión entre estos y el jugador, así cuando haya una colisión se reste una vida como se explicó previamente. La segunda figura muestra cómo se hizo para que los enemigos se muevan aleatoriamente dentro del canvas, mediante el randomrandint, que se usan un rango de números enteros para que se ejecute continuamente y así se determine la posición del enemigo dentro del canvas. Asimismo, se hizo 	que cada vez que el enemigo colisione con el jugador se inicie un sonido y le de al jugador una mejor experiencia con el juego de acuerdo con la temática elegida. 
Adicionalmente se hicieron otras clases para que el juego pudiera funcionar correctamente, dentro de estas están la del tiempo que aumenta en segundos y cuando llega a 60 segundos se guarda el puntaje del jugador en un documento Txt. Esto se muestra en la figura 8 que divide la lista de puntajes para mostrarla en la pantalla de mejores puntajes, la interfaz gráfica de dicha parte del código se muestra en la figura 8.1 se muestra en: 

Figura 8: ![](https://github.com/AllanChen03/Proyecto2/blob/4c5e3ca92bb60013d5ac611d3ec181f1616287d8/Figura%208.png)   
     
Figura 8.1: ![](https://github.com/AllanChen03/Proyecto2/blob/4c5e3ca92bb60013d5ac611d3ec181f1616287d8/Figura%208.1.png)  

Por último están las clases de Ganador, Perdedor y Best Score, las cuales son pantallas secundarias “TopLevel” que se abren si el jugador gana la partida pierde como se muestra en la Figura 9 (pantalla del ganador) y Figura 10 (pantalla del perdedor). Dependiendo de esto se abre la pantalla de mejores puntajes que muestra los 7 mejores puntajes ordenados de mayor a menor.

Figura 9: ![](https://github.com/AllanChen03/Proyecto2/blob/4c5e3ca92bb60013d5ac611d3ec181f1616287d8/Figura%209.png)

Figura 10: ![](https://github.com/AllanChen03/Proyecto2/blob/4c5e3ca92bb60013d5ac611d3ec181f1616287d8/Figura%2010.png)

Conclusión

Se puede concluir que la programación orientada a objetos facilita el desarrollo del código y de la manipulación de las distintas partes del video juego. Permite modelar en un computador cosas de la realidad e imaginación. Permitió que un código se desarrollara en una menor cantidad de líneas y que se pudieran utilizar funciones para otras partes de la interfaz. Es de gran ayuda para hacer que el trabajo sea eficiente, evita errores, ahorra tiempo y en este caso que se utilizó Python como lenguaje y Tkinter como biblioteca le permite al usuario interactuar de forma dinámica con el computador y darle una experiencia más real con el video juego.
Con el concepto de herencia  de la POO se pudo lograr el desarrollo del videojuego, ya que permite que de una clase principal sus características o funciones se puedan aplicar en otras partes del código las cuales necesiten hacer uso de estas. Ahorra espacio y hace el producto más eficiente. 


