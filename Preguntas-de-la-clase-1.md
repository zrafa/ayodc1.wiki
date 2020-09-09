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




