# Introducción
Parabolic Shot es un juego construido mediante la libreria Pygame y en apoyo con librerias como Numpy y Math. El juego se contruyó a partir de la superposición de imagenes cuyas posiciones son dadas por un conjunto de vectores que presentan todas las posiciones de los objetos. El juego se encuentra enfocado en la programación orientada a objetos y se encuentra totalmente escrito en lenguaje Python.

***
# Estructura
Un archivo main llamado proyecto.py y dos archivos librerias llamados mov.py y menu.py constituyen el juego. El script proyecto.py incluye la mayor parte funcional del código, alojando el arranque del juego, el manejo de los menús, la creación de clases y objetos, entre otros. El script mov.py es un módulo de cálculo que permite dadas unas condiciones iniciales establecidas por el main crear un conjunto de vectores que finalmente originan toda la cinemática asociada al juego. Por otra parte el script menu.py pretende almacenar algunas funciones de creación de menús, esto con el fin de dar organización y reducir la extensión del main.

## Modelo de clases
Una clase es empleada en el main del proyecto. La clase mundo permite la creación de los diferentes niveles que se ejecutan a lo largo del juego. Los objetos de la clase mundo, son creados mediante el menú interno del juego, donde se llama directamente a la función main de la clase mundo. Los objetos se contruyen a partir de atributos definidos en diccionarios y que poseen todas las variables necesarias para definir los diferentes niveles, desde sonidos, imagenes, caracteristicas físicas y hasta definiciones de límites dentro de los niveles. 

La principal función de dicha clase es la función main(). Esta función se encarga de la creación de la interfaz gráfica, la reproducción de sonidos, la captura de información desde el teclado, entre otras funciones. Funciones auxiliares son empleadas por la función main() como lo son rotate(), pos_obstaculo(), nueva_pos() y dibujar(). Estas funciones se encargan de ejecutar segmentos de código que se repite frecuentemente dentro de main().

rotate() se encarga de la rotación de imagenes, ofrece una forma fácil de ejecutar movimientos de rotación como la realizada por el jugador sobre el cañon al presionar las teclas izquierda o derecha.

pos_obstaculo() es la función encargada de calcular la rotación del satélite artificial Rover al rededor del objetivo en el planeta Ganimedes. Dado que a lo largo del lanzamiento, los objetos se encuentran en movimiento fue necesario determinar en cada instante la posición de dicho objeto dada las nuevas posiciones del objetivo. Esta función en composición con el movimiento del marco de referencia del juego permite obtener dicho efecto de rotación.

nueva_pos() es la función encargada de calculas las posiciones de los obstáculos con trayectorias independientes Fenix y Rover. Surgió de la reutilización de código previo, esta función se encargaba de calcular las posiciones de todos los objetos del plano del juego dadas las variables: posición inicial, velocidad inicial, gravedad y tiempo. Esta función presenta deficiencias en el cálculo preciso de movimientos debido a que calcula posiciones en intervalos de tiempo marcados mediante ciclos de pygame, dicho tiempo no se correlaciona con el tiempo real.

dibujar() es la función encargada de permitir la visualización en pantalla dadas las imagenes y las posiciones a dibujar.

Previamente a la inicialización del ciclo que permite la ejecución del juego, son declaradas las variables de inicialización del juego tales como step, angle, fino, colision, disparo, etc. Estas variables establecen los valores iniciales y en muchas ocasiones son . 

Dentro de la función main() de la clase mundo se encuentra el ciclo while que permite la ejecución del juego. Allí se establecen las interrupciones de teclado, la captura de información mediante los controles, la visualización de las imagenes, la gestión de las variables de juego como colision, gameover, etc, la visualización de los cuadros informativos y el minimapa.

## Interfaces de menú
El juego presenta diferentes tipos de pantallas, estas interfaces son definidas dentro de funciones. mundo_main(), intro_game(), outro(), creditos() e intrucciones_juego() son las diferentes interfaces empleadas en el juego.

mundo_main() descrita previamente crea la interfaz principal del juego, allí se posicionan las imagenes del juego. Las imagenes del fondo del mapa corresponden a imágenes de tamaño 4000x4000 pixeles, el tamaño de la pantalla que visualiza el jugador corresponde a una porción de pantalla de tamaño 800x750 pixeles. Durante los diferentes movimientos de traslación de la bala, la pantalla que visualiza el jugador mantiene la posición relativa de la bala centrada en la pantalla mientras el resto de imagenes se desplazan. Un ejemplo se muestra en la siguiente figura.

![](https://github.com/debernall/Proyecto_Programacion/blob/d9397d07fcee93604b6500f91aca8c8acbdbe4db/img_wiki/12.png)

Esta interfaz tambien presenta en pantalla un minimapa que presenta un representación a escala de los objetos presentes en el mapa. Dada la gran extensión del mapa, la escala de los objetos como el cañon, la bala, el objetivo o los obstaculos se muestran a una escala mayor, esto con el fin de facilitar su visualización. En el minimapa, el unico elemento que se desplaza es la bala, que para efectos interactivos se representa con color rojo.

La interfaz intro_game() dibuja el menú principal del juego, allí se reproduce el sonido de fondo principal del juego, se da acceso al menú intrucciones y se permite salir del juego. Esta interfaz no direcciona directamente al jugador a los diferentes niveles, sin embargo tras su cierre y gracias a la gestión del menú interno del juego es posible acceder a los diferentes niveles. 

La interfaz outro() corresponde al menú de gameover. Este menú tiene un funcionamiento similar al anterior a diferencia que ofrece acceso a los cŕeditos y un llamado al menú principal. El menú interno del juego activa uno de los bucles del juego mediante dicha interfaz, la inicialización de este bucle while reinicia las variables nivel y puntos que permiten acceder a los diferentes niveles.

Las interfaces creditos() e intrucciones_juego() son pantallas que muestran información extra del juego.

## Menú interno de juego
Dos ciclos while son empleados para la ejecución del juego, inicialmente se ejecuta intro_game() la cual permite la visualización del menú principal, tras su cierre se ejecuta un primer ciclo while que permanece activo siempre. Este ciclo se mantiene gracias a la variable "jugar" que nunca cambia su estado, tras cada ciclo se establecen condiciones de inicialización de juego como nivel=0 y puntos=0. Este bucle while permite al jugador reiniciar el juego y recorrer todos los niveles desde el principio.

Un segundo bucle while se ejecuta posteriormente, este se mantiene activo gracias a jugar_outro=True, variable que si puede cambiar su valor si el jugador ha pasado a través de todos los niveles. Un conjunto de condicionales dirigidos por la variable nivel permiten la creación de los objetos mundo y su consecuente ejecución. Las teclas A y S durante la ejecución de la función mundo.main() retornan un valor de True que se carga en la variable jugar_outro, manteniendo este segundo bucle while activo. La única forma de finalizar este bucle consiste en superar el nivel 10 o por medio del comando pygame.quit() que se ejecuta con la tecla escape o cerrando la ventana.

Al finalizar el segundo bucle, se muestra el menú de gameover. El cual permitirá al jugador si lo desea reiniciar los contadores nivel y puntos para jugar de nuevo.

        jugar=True
        jugar_outro=True
        intro_game()
        while jugar:
          nivel=0
          puntos=0
          while jugar_outro:
              if nivel==0:
                  jugar_outro=mundo.main(space)
              elif nivel==1:
                  jugar_outro=mundo.main(luna)
              elif nivel==2:
                  jugar_outro=mundo.main(gliese)
              elif nivel==3:
                  jugar_outro=mundo.main(ross)
              elif nivel==4:
                  jugar_outro=mundo.main(proximab)
              elif nivel==5:
                  jugar_outro=mundo.main(marte)
              elif nivel==6:
                  jugar_outro=mundo.main(triton)
              elif nivel==7:
                  jugar_outro=mundo.main(ganimedes)
              elif nivel==8:
                  jugar_outro=mundo.main(tierra)
              elif nivel==9:
                  jugar_outro=mundo.main(kepler)
              elif nivel==10:
                  jugar_outro=mundo.main(tokio)
              else:
                  jugar_outro=False

          jugar_outro=outro('Menú','intentalo de nuevo')`

***
# Funcionamiento
## Creación de niveles

## Variables iniciales

## Interrupciones de teclado

## Variables de juego

## Marco de referencia y sistema coordenado

## Funciones de posición
### Implementación de vectores de posición
### Aproximación por métodos numéricos
### Obtención de vectores de posición
### Parábolas de seguridad

***
# Instalable
## Windows

## Linux

***
# Como contribuir con el proyecto
## Interfaz de creación de mundos
## Ecuaciones de movimiento
## Obstáculos
## Optimización


Los textos y las imágenes que aparecen en la interfaz se cargan en archivos de texto y png respectivamente. Luego se define una función para cada parte de la interfaz, es decir, créditos e introducción, y mediante condicionales que funcionan mientras el ciclo while de cada función
continúe, se hace que pygame reconozca los clics del mouse para continuar. Luego se definió la clase mundo, la cual admite una lista de 27 parámetros, con los datos sobre la gravedad, obstáculos, factor de pérdida en colisión contra el suelo, factor de resistencia del aire, posición del objetivo, etc.

La posición del objetivo se define entre unos rangos que vienen de los parámetros de la clase mundo, y se genera mediante una función random en ese rango de posiciones. 

Hay obstáculos en movimiento y estacionarios, en todos los casos cuando se produce el choque se pierde. Y la colisión se determina calculando la distancia entre los centros de la bola y el obstáculo, y con un condicional se pone el radio a partir del cual se considera colisión, y este radio está relacionado con el tamaño de la imagen del obstáculo. Los obstáculos tienen movimientos periódicos, por lo que es relativamente fácil predecir sus posiciones. Con condicionales se invierten las velocidades cuando llegan a los bordes del mapa.

En otra carpeta se definieron las funciones que calculan las posiciones, por lo que desde la carpeta principal se importan las funciones, con estas se guardan las posiciones en un vector y ya solo es llamar las componentes, y no es necesario hacer más cálculos después de usada, es decir, ya se tiene toda la trayectoria en el vector.

El juego es interactivo ya que permite al jugador cambiar el ángulo y la velocidad inicial, y esto se hace mediante condicionales dentro del ciclo principal, los cuales dan opción al jugador de aumentar o disminuir el ángulo y la velocidad inicial a partir de las flechas del teclado. Y se hizo un mini mapa, el cual es una versión a escala del principal, por lo que se hizo fue multiplicar las variables por un factor de escala y pintarlos nuevamente, con imágenes cargadas en tamaño reducido.

#********************************** USO DE LA FUNCION POSICIONES *******************************

         ##################  COLOCAR LAS CONDICIONES INICIALES DEL LANZAMIENTO EN S.I.
         # x0=0                            #POSICION INICIAL DE LA BALA EN X
         # y0=0                            #POSICION INICIAL DE LA BALA EN Y  
         # theta0=1.6*math.pi/4            #ANGULO DE LANZAMIENTO
         # v0=16                           #MAGNITUD DE VELOCIDAD INICIAL
         # g=9.8                           #GRAVEDAD
         # e=0.8                           #FACTOR DE PERDIDA DE VELOCIDAD
         # xlim=100                        #LONGITUD MAXIMA DEL TABLERO EN X
         # ylim=10000                      #LONGITUD MAXIMA DEL TABLERO EN Y
         # epsilon=0.0001                  #ESPACIAMIENTO DEL VECTOR TIEMPO
         # impactos=((20,3,1.1,False),(35,8,2,True),(10,8,2,False))    #VECTOR DE OBSTACULOS Y OBJETIVO: (X_CENTRO,Y_CENTRO,RADIO,TRUE:OBJETIVO/FALSE:OBSTACULO)
         # max_rebotes=10                  #PERMITE ESTABLECER UN MAXIMO DE REBOTES

         ################   FUNCION QUE DA COMO RESULTA UN 4 VECTORES: X(t), Y(t), t y de nuevo devuelve impactos
         #(x,y,t,impactos)=posiciones.posiciones(x0,y0,theta0,v0,g,e,xlim,ylim,epsilon,impactos,max_rebotes)
         #posiciones.graficar(a[3],a[0],a[1])

         ################    LOS VECTORES ENCONTRADOS DEFINEN LA TRAYECTORIA DE LA BALA
         ################    para obtener el efecto de desplazamiento se deben aplicar transformaciones
         ################    1. Las reflexiones en x,y se obtienen con x'=-x, y'=-y
         ################    2. Las traslaciones permiten ubicar cada elemento en un posicion primada
         ################    3. Aplicar un escalado de los puntos que esta relacionado por la proporcion metros/pixel

         ################    UN CONJUNTO DE VECTORES DETERMINAN EL DESPLAZAMIENTO TOTAL DEL SISTEMA
         ################    no es necesario calcular repetidamente dicho vector, se debe calcular una sola vez
         ################    teniendo en cuenta que x,y son funciones de t. Las coordenadas en un tiempo dado
         ################    deben calcularse asi:
         ################    1. Establecer un t1(s) en el bucle principal del juego
         ################    2. Buscar con k=np.where(t>t1)[0] la posicion del elemento del vector que cumple la condicion
         ################    3. La posicion obtenida (x,y) para un t1 dado será: (x[k],y[k])
         ################    4. Aplicar las transformaciones necesarias
         ################    Conviene definir un origen en la parte inferior derecha (traslacion1)
         ################    Luego calcular las posiciones de los objetos respecto a dicho nuevo origen (traslacion2)
         ################    Aplicar una reflexión sobre el sistema de puntos para obtener el efecto de desplazamiento
         ################    Aplicar el escalado de los puntos
         ################    El minimapa puede ser obtenido de manera similar pero con un segundo escalado
