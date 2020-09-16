**(la clase 1 habla sobre las tecnologías con las que se construyen las computadoras, sus limitaciones, las abstracciones con las cuales se puede superar la complejidad que presenta, sobre qué es una arquitectura y qué es una microarquitectura u organización)**

**Un programa utiliza mas memoria que otro por la agrupación de tipo de datos?**

No diría que tanto por el tipo, aunque puede verse así. Es por el TAMAñO de cada dato y la alineación que imponen los procesadores modernos. Pero sí, con eso en mente, agrupando los del mismo tipo ayuda

**Profe, los .word y los .float ocupan lo mismo entonces, no?**

Si, una palabra de 32bits.
Pero, si la arquitectura tiene una palabra de 64 bits hay que ver
porque float corresponde al ieee 754 que vieron en IC. Que es de 32bits
Hay un .double que es un punto flotante ieee 754 de doble precisión
y es de 64bits. Conclusión: si en la arquitectura la palabra es de 64bits puede suceder que .word ocupe 64bits, pero float 32bits.

**Entonces el tamaño de las palabras también varía dependiendo de si es una arquitectura de 32 y de 64 bits**

Claro, de hecho, cuando alguien te dice : "la arquitectura es de 64 bits" en realidad está diciendo "la arquitectura tiene una palabra de 64bits"

**profe al final una palabra es cada una de estas? (foto de un contenido en memoria agrupado de a 4 bytes)**

En este caso se podría decir que sí. La palabra es el tamaño del dato con el cual la ALU de la CPU realiza operaciones aritmética lógicas.
En la foto que me mostrás en realidad son datos que están en RAM. Están agrupados ahí de a 4 bytes (de a palabra), pero simplemente para verlos de una manera.
En la RAM son todos bytes individuales, y cada uno con su dirección.
Lo que sí, cuando uno "desarrolla un programa" y lo compila, el compilador coloca en la RAM las variables de tu programa que tengan el tamaño de la palabra alineadas.

**o sea que cuando usan el termino "palabra" es porque son 32 bits**

No siempre. En el ejemplo sí, es 32 bits y en la materia veremos MIPS de palabra de 32bits.
Tu celular podría tener una microprocesador de arquitectura ARM con una palabra de 64bits. 
Si ese  es el caso, entonces en la arquitectura del microprocesador de tu smartpohone la palabra sería de 64bits

Depende de la arquitectura. Existen tambien microprocesadores MIPS donde la palabra es de 64bits.
Te vuelvo a repetir a ver si ayuda: la palabra es el dato natural con el que opera la ALU de la CPU. SI el fabricante hizo un microprocesador con una ALU que opera con palabras de 32bits, entonces ese "microprocesador es de 32bits"

**La ultima que me quedó es en el ejemplo de la matriz, usted dice que los 2 programas son iguales porque a fines ambos recorren la matriz: ¿por qué aunque recorran de manera diferente siguen iguales??**

Bueno, en realidad "realizan el mismo algoritmo". Supongamos que una profesora de programación les dé como tarea:
"desarrolle un programa que recorra 100 veces la matriz, y en cada iteración le sume 1 al elemento de la matriz". Ambos programas resuelven la tarea que dió la profesora. En ese sentido son iguales.

**profe un S.O puede estar en diferentes bits que el procesador?**

Usualmente en PC, un microprocesador de 64bits podría tener una opción de funcionar y operar con instrucciones de palabra de 32bits. Por lo que se podría tener un sistema operativo de 32bits en un micro de 64bits. PERO NO SIEMPRE. Depende de la compatibilidad que le dió el fabricante del micro.

**y ahora sale x86 para confundirme, pero creo que eso es el S.O que esta en 86 o no profe?**

x86 es el nombre de la arquitectura de los microprocesadores de las PC y las netbooks. MIPS es otra arquitectura, ARM es otra arquitectura diferente (es la de tu smartphone), x86 es otra arquitectura diferente (la de las PC).

**En uno de los canales se dieron cuenta que había un error en el video, y que las estructuras de datos de los programas mem1.c y mem2.c no eran exactamente iguales**

En el otro canal notaron que en el ejemplo del video de mem1.c vs mem2.c hay un elemento en la estructura de datos de diferente tipo (un error). Modificamos el código para que queden iguales los elementos, y aún así mem2 utiliza como 40 millones menos de bytes. Esto es porque la diferencia no está en ese elemento, sino en como dice la teoría, en la alineación.




