# Práctica 4 - Global Navigation

Esta práctica consiste en desarrollar un taxi autónomo capaz de desplazarse por una ciudad hasta un destino elegido con un clic en el mapa, siguiendo el camino más corto y yendo únicamente por la carretera. Para ello hemos implementado un algoritmo de navegación global basado en el campo de potencial (Gradient Path Planning) mediante el algoritmo Wave Front, donde el destino actúa como un pozo de potencial y las paredes como barreras, y el coche desciende por la pendiente resultante hasta llegar.

## Funcionamiento General

### Procesado del mapa

El mapa de la ciudad es una imagen en escala de grises de 400x400 píxeles. Cada píxel representa una celda de 1,25 m del mundo (el escenario mide 500 m y su centro está en el origen). Consideramos carretera todo píxel con valor mayor que 127 (blanco) y obstáculo el resto.

Para pasar de coordenadas del mundo ***(x_w, y_w)*** a una celda del mapa hay que tener en cuenta que los ejes de la imagen están girados respecto a los del mundo: la columna depende de *y_w* y la fila depende de *x_w*.

<img width="325" height="60" alt="image" src="https://github.com/user-attachments/assets/959b3282-480b-4abd-b058-8ea67067b16b" />

Trabajamos siempre con celdas en formato (fila, columna) y solo invertimos el orden al hablar con la interfaz gráfica, que espera (columna, fila).

### Ajuste del destino y del coche a la carretera

Como las calles son estrechas, un clic o la posición del coche pueden caer en una celda oscura. Por eso, tanto el destino como el coche se mueven a la celda de carretera más cercana, siempre que esté a menos de 10 celdas. Si no hay ninguna, se avisa y no se planifica.

### Campo de penalización

Para que el coche no vaya pegado a las paredes calculamos, una sola vez al arrancar (solo depende del mapa), la distancia *d(n)* de cada celda al obstáculo más cercano. Se obtiene con una búsqueda en anchura que parte a la vez de todas las celdas oscuras y que se detiene a *D = 3* celdas. La penalización de cada celda es:

<img width="325" height="60" alt="image" src="https://github.com/user-attachments/assets/5b8a144f-5276-49b9-b2f1-44a99db39c89" />

Así una celda pegada a una pared cuesta mucho más que una celda del centro de la calle, y a partir de $D$ celdas de distancia la penalización es nula. Esta penalización es la que evita los choques, porque obliga al camino a centrarse en la calzada.

### Campo de propagación (Wave Front)

Desde el destino lanzamos una onda, como una ola que se expande, que asigna a cada celda el coste de llegar hasta ella. Se usa una búsqueda en anchura con 8 vecinos, donde un paso recto tiene coste *s = 1* y uno diagonal *s = sqrt{2}*. Los movimientos en diagonal no pueden cortar esquinas, es decir, las dos celdas laterales también tienen que ser carretera.

La penalización se suma en cada celda por la que pasa el camino, no al final:

<img width="325" height="60" alt="image" src="https://github.com/user-attachments/assets/ca2bbfa5-5dcd-4a02-8ce6-1378d0e725d3" />


siendo *c* la celda desde la que se expande la onda y *n* su vecina. Si una celda recibe más tarde un coste mejor, se vuelve a expandir. De este modo el campo resultante tiene un único mínimo, el destino, con $*C = 0*, y desde cualquier celda siempre hay un vecino con menor coste. Esto evita quedarse atascado en mínimos locales.

Además, no hace falta calcular todo el mapa. En cuanto la onda alcanza la celda del coche, se fija un límite:


<img width="325" height="60" alt="image" src="https://github.com/user-attachments/assets/16616694-b768-4d0a-ae4f-e14cf21288ff" />


y las celdas con un coste mayor no se siguen expandiendo. Un camino óptimo hasta el coche nunca pasa por celdas más caras que el propio coche, así que el resultado no cambia. Además, así solo se calcula la zona entre el destino y el coche.

### Visualización del campo y de la ruta

El campo se muestra como una imagen en escala de grises: el destino es la zona más oscura y el color se aclara conforme sube el coste. Las celdas que no se han explorado y los obstáculos se quedan en negro, de modo que solo se ve coloreada la zona que realmente interviene.

La ruta se dibuja una vez por cada destino bajando por el gradiente: desde la celda del coche se avanza siempre al vecino de menor coste hasta llegar al destino. Esta ruta es solo una ayuda visual, el coche no la sigue punto por punto.

### Navegación hacia el destino

En cada ciclo el coche mira la ventana de celdas que le rodea, de *(2R+1)x(2R+1)* celdas con *R = 4*, y se queda con la de menor coste, que será su punto local al que apuntar:

<img width="325" height="60" alt="image" src="https://github.com/user-attachments/assets/70b537bc-246b-404b-8df0-1a8fa0c4732f" />

Como cada ciclo parte de la posición actual, el coche no necesita guardar una ruta y, si se desvía, sigue bajando por el campo desde donde esté. Si llegara a salirse de la zona explorada, la onda se vuelve a lanzar desde su posición.

### Control de velocidad y giro

El error de ángulo es la diferencia entre la dirección hacia el punto local *(x_l, y_l)* y la orientación *θ* del coche, llevada al intervalo *[-π, π]* para girar siempre por el lado corto:

<img width="325" height="60" alt="image" src="https://github.com/user-attachments/assets/fd111541-df70-4911-9990-9f0a57cb571e" />

La velocidad angular es proporcional a ese error, y la lineal se reduce cuanto más desalineado va el coche, con un mínimo para que nunca se pare en las curvas:

<img width="338" height="60" alt="image" src="https://github.com/user-attachments/assets/41f07bfe-ea66-4ed2-aad1-f4bc6ed09aea" />

con *K_w = 1,4*, *K_v = 2,0*, *V_max = 6* y *V_min = 1,2*.

Se considera que el coche ha llegado cuando está a menos de 3 m del destino, momento en el que se detiene y espera un nuevo clic. Al recibir un destino nuevo se para el coche y se vuelve a planificar.

## Problemas Encontrados

Uno de los principales problemas fue la planificación de rutas sobre zonas negras del mapa, que corresponden a obstáculos o zonas no transitables. Esto provocaba que el coche intentara atravesar áreas por las que no podía circular. 

También encontramos problemas al seleccionar destinos. En ocasiones, al hacer clic dentro de celdas que visualmente eran blancas, el sistema no las reconocía como transitables, impidiendo seleccionarlas como destino.


## Conclusión

El algoritmo Wave Front con penalización permite al taxi alcanzar distintos destinos de forma autónoma, evitando obstáculos y adaptándose a posibles desviaciones sin necesidad de almacenar una ruta.

## Video del Funcionamiento

[Video del Funcionamiento](https://youtu.be/AbS0bID7kT8)
