# Práctica 5 - Laser Mapping

Esta práctica consiste en programar un robot con sensor láser y odometría para que construya, mientras deambula por una nave industrial, un mapa de ocupación probabilístico en forma de rejilla. Para ello hemos implementado una exploración reactiva y un algoritmo de mapeo con posición conocida, donde cada celda guarda la probabilidad de estar ocupada y se actualiza con cada medida del láser mediante la regla de Bayes.

## Funcionamiento General

### Mapa de ocupación

El mapa es una rejilla de 970x1500 celdas, una por píxel de la imagen de la interfaz. Cada celda guarda la probabilidad *p* de estar ocupada y todas parten de *p = 0,5* (desconocido). Se representan en escala de grises, de modo que las celdas ocupadas se ven en negro, las libres en blanco y las desconocidas en gris:

<p align="center"><i>pixel</i> = 255 · (1 − <i>p</i>)</p>

### Del láser al mapa

El láser da 360 medidas, una por grado. Como apenas se abre angularmente, cada medida se aproxima por una línea recta. Dada la posición *(x, y)* y la orientación *θ* de la odometría, el punto donde termina el rayo *i* con distancia *d* es:

<p align="center"><i>x</i><sub>f</sub> = <i>x</i> + <i>d</i> · cos(<i>θ</i> + <i>α</i><sub>i</sub>)</p>
<p align="center"><i>y</i><sub>f</sub> = <i>y</i> + <i>d</i> · sin(<i>θ</i> + <i>α</i><sub>i</sub>)</p>

siendo *α_i* el ángulo del rayo respecto al frente del robot. Solo usamos el láser hasta 3 m: si *d < 3 m* el rayo ha chocado con un obstáculo y si no, solo marcamos espacio libre. Las celdas que atraviesa el rayo se consideran libres y la celda donde termina, ocupada.

### Modelo sensorial y regla de Bayes

Una celda tiene probabilidad de estar ocupada de *0,75* si el rayo termina en ella y de *0,35* si la atraviesa. Para combinar las medidas trabajamos con odds, ya que así la regla de Bayes se reduce a una multiplicación:

<p align="center"><i>odds</i> = <i>p</i> / (1 − <i>p</i>)</p>
<p align="center"><i>r</i><sub>fin</sub> = 0,75 / 0,25 = 3</p>
<p align="center"><i>r</i><sub>paso</sub> = 0,35 / 0,65 ≈ 0,54</p>

Con cada medida se actualiza la celda y se vuelve a probabilidad:

<p align="center"><i>odds</i><sub>nuevo</sub> = <i>odds</i><sub>anterior</sub> · <i>r</i></p>
<p align="center"><i>p</i> = <i>odds</i><sub>nuevo</sub> / (1 + <i>odds</i><sub>nuevo</sub>)</p>

### Saturación y protección de paredes

Para que la inercia probabilística no sea excesiva y una celda siempre pueda corregirse, limitamos la probabilidad:

<p align="center">0,02 ≤ <i>p</i> ≤ 0,98</p>

Además, una celda con *p ≥ 0,9* se trata como pared firme y los rayos que la cruzan ya no le restan evidencia de libre.

### Independencia de las medidas

Escaneos tomados con el robot casi parado son prácticamente iguales, y sumarlos todos haría el mapa demasiado seguro. Por eso solo se actualiza en el primer escaneo y después cuando el robot se ha movido o girado lo suficiente:

<p align="center">√((<i>x</i> − <i>x</i><sub>ant</sub>)² + (<i>y</i> − <i>y</i><sub>ant</sub>)²) &gt; 0,3 m</p>
<p align="center">o bien</p>
<p align="center">abs(<i>θ</i> − <i>θ</i><sub>ant</sub>) &gt; 0,2 rad</p>

### Exploración

La exploración es reactiva y no usa el mapa: el robot avanza recto y, si el láser ve un obstáculo a menos de 0,8 m en su cono frontal (±30°), para y gira hacia el lado contrario.

### Prueba con odometría ruidosa

Al comparar el mapeo con los tres niveles de ruido en la odometría se observa cómo la acumulación de error degrada la consistencia geométrica:

* **Bajo ruido (`getOdom`):** El robot mantiene una trayectoria coherente y las paredes se dibujan rectas, alineadas y con contornos bien definidos tanto en muros exteriores como en estanterías.
* **Ruido medio (`getOdom2`):** Aparece una leve deriva angular en los giros, generando paredes ligeramente inclinadas, doble trazado ("rebabas") y pérdida de nitidez en los obstáculos internos, aunque el mapa sigue siendo reconocible.
* **Alto ruido (`getOdom3`):** La deriva acumulada descoloca por completo las medidas; las paredes se superponen en distintos ángulos, los pasillos se duplican y el mapa colapsa perdiendo la estructura real de la nave.

## Problemas Encontrados

Uno de los problemas principales fue que las paredes se borraban. Cuando el robot pasaba varias veces cerca de una celda negra, algunos rayos rasantes la cruzaban y le restaban evidencia de libre, hasta que acababa blanca. Lo resolvi protegiendo las celdas con probabilidad alta.

## Conclusión

El modelo sensorial probabilístico, la regla de Bayes con saturación y una exploración reactiva permiten al robot construir de forma autónoma un mapa de la nave, cuya calidad depende de lo bien que se conozca su posición.

## Video del Funcionamiento

[Video del Funcionamiento sin ruido](https://youtu.be/zObKSjPbz4k)

[Video del Funcionamiento con ruido medio](https://youtu.be/3VEUd_ugYeg)

[Video del Funcionamiento con ruido alto](https://youtu.be/Vb_HOkT_l-0)
