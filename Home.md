# Respuestas a las preguntas planteadas en el enunciado del TP
### ¿Qué es una wiki?¿Para que suele usarse?
El término wiki​ ​ alude al nombre que recibe una comunidad virtual, cuyas páginas son editadas directamente desde el navegador, donde los mismos usuarios crean, modifican, corrigen o eliminan contenidos que, habitualmente, comparten. 
Suelen utilizarse para cualquier cosa, desde repositorios o listas de enlaces web debidamente organizados hasta la creación de enciclopedias.

***


### Explique con sus propias palabras cuál es la diferencia entre memoria dinámica y estática. ¿Cuáles son las características de cada una? ¿En qué casos se debe usar cada una?
* La **memoria estática** es la memoria que se reserva **antes** de la ejecución de un programa y **no se puede modificar** su tamaño durante la misma. Es el espacio de memoria que se reserva al crear variables de tipo primitivas o arreglos estáticos.
* La **memoria dinámica** es la memoria que se reserva **durante** la ejecución de un programa y su tamaño **puede ser modificado** durante la misma. Es utilizada cuando el espacio de memoria que se va a utilizar durante la ejecución de un programa no es conocida a priori.
* **Diferencias:**
1. La memoria reservada de manera estática es guardada en el Heap mientras que la memoria estática es guardada en el Stack.
2. La memoria dinámica puede ir variando su tamaño durante la ejecución del programa, mientras que la estática debe ser definida antes de la ejecución 
del programa.
3. En C, el espacio almacenado en la memoria dinámica debe ser liberado por el programador, sino podría quedar almacenada indefinidamente. En cambio, la memoria estática se libera automáticamente al finalizar la ejecución.
4. Reservar memoria de forma dinamica puede acarrear problemas de rendimiento, ya que se deben realizar operaciones adicionales para el correcto funcionamiento de la misma. Sin embargo, la memoria reservada de forma estática esta administrada de una manera muy eficiente durante el tiempo de compilado del programa.