**Descripción del problema**

Se tendrá que realizar un programa que integre una interfaz gráfica en la cual se puedan crear circuitos con compuertas lógicas. Se pueden arrastrar los circuitos primarios y los creados anteriormente desde una barra de tareas, además se debe crear la tabla de verdad del circuito.

**[Planificación y administración del proyecto](https://github.com/DarkUchR/Proyecto-1-Datos-I/projects/1)**

**Diagrama de clases**

"Imagen":https://docs.google.com/document/d/16c23nrepJT71vAe_Agns7KktpDS9HmZzpkcO9PuGk2w/edit

**Descripción de las estructuras de datos desarrolladas**

Se utilizaron dos estructuras de datos para la creación del proyecto; una lista enlazadas en la cual se encuentran como datos las figuras de los circuitos, sus nodos serían las conexiones de entrada y salida de cada circuito, la lista utilizada es una propia de Java, la cual es la LinkedList() . Además de mostrar crear una matriz que da como resultado la tabla de verdad del circuito; la matriz es creada desde cero, los cálculos generados a partir de cada figura son los que se muestran, su ancho y largo varían de la cantidad de figuras utilizadas y además de la cantidad de entradas utilizadas.

**Descripción detallada de los algortimos utilizados**

La solución completa está diseñada con la librería JavaFx, de la cual se toman las ventanas, el pane, botones, lineas y de más, que representan la parte gráfica de nuestra aplicacion, además se utiliza un file chooser para escoger desde nuestro directorio de elementos las imagenes que representan cada compuerta lógica. Para el drag and drop se utilizan varios actionevent y mouseevent, los cuales nos ayudan a mover las imagenes.

**Plan de iteraciones, historias de usuario acomodadas por criticalidad**

![https://docs.google.com/document/d/1ZvFchPn99jPiCDqzHRPWz5RW-7J0FAbuXC4Jawlqm-E/edit](Historias de usuario acomodadas por criticalidad)
