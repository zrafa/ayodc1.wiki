**(la clase 2 habla sobre diseño lógico y circuitos combinacionales)**

**profe lo que hace lb, seria que toma un bit de otro registro o simplemente dice que es con signo ese byte?**

lb : toma un byte (no bit) desde la MEMORIA
 (NO de un registro)
lo trae al procesador, le extiende el signo a 32bits, lo carga en un registro.

**no entiendo de donde saldrían los valores del Carryln (en la tabla de verdad de la ALU de un bit)**

CarryIn es una entrada mas en el sistema.  Tenés que completar la tabla con todas las combinaciones posibles de las entradas.

**Profe, en el diagrama no se podrían omitir los NOT?**

Si no se usan se pueden omitir. SImplemente en un primer momento se colocan todos, porque permite hacer el diagrama de una manera sistemática

**Pero no podria simplificar y decir que con que dos valores ya sean 1 el resultado es positivo?**

Si pero el sistema tiene 3 entradas. Como lo simplicarías vos? (atenti: la mayoría de los circuitos pueden simplificarse utilizando una técnica llamada Mapas de Karnaugh, así que es válido).
Nosotros no veremos técnicas de simplificación de diseño lógico por falta de tiempo (tenemos que avanzar con los temas siguientes). Simplemente se indica que en todo caso se pueden simplificar (hoy en día eso lo hacen automaticamente los programas/software de diseño).

**las expresiones booleanas, pueden ser almacenadas en memoria o se liga a la arquitectura de un microcontrolador?**

Hay que vislumbrar (aunque puede ser dificil) el contexto. Como se intenta explicar en el video, estamos hablando de una teoría de diseño, para el proceso de análisis (y tal vez desarrollo) de circuitos digitales, que es HARDWARE.
Por lo tanto, las expresiones booleanas son un paso en el análisis y diseño del circuito. Esto o : se sintetiza en hardware (se fabrica con transistores en circtuiso CMOS, o en otra tecnología como chips FPGA, o PLA), o se utiliza para entender algún diseño mas global (lo que queremos nosotros).
En ambas situaciones estamos hablando de hardware y no de software (por lo que no hay memoria en sí, ni tampoco se almacena en memoria como datos : por si por ahí vislumbraste que lo podrías tener en memoria tipo una variable de un programa).

**es decir esas expresiones plasmadas en el hardware, puede dar diferentes expresiones dependiendo de un factor externo por ejemplo la memoria**

Esas expresiones sirven para hacer hardware. Por ejemplo hago un circuito digital que hace esto: si la heladera tiene mas de 10 grados la enciendo. Si tiene menos la apago. 
Se puede construir este circuito, como un circuito combinacional. Hago las expresiones booleanas de este circuito. Luego con transistores fabrico el hardware. Son uno dos o 3 transistores. FIN. Es hardware. No hay memoria, no es una compu. Y se usó una expresión booleana en algún momento del análisis.

**profe no entiendo lo de los circuitos, significa que eso es lo que intentan construir en hardware y que termine ejecutando la logica? (imagen de compuertas AND, OR, NOT)**

Belén, para el diseño de circuitos se usan compuertas básicas (que son las de la imagen). Esas compuertes pueden fabricarse con transistores (en la vida real). Combinándolas podés procesar funciones logicas. Y hacer el hardware que prenda o apague señales de salida de acuerdo a las entradas. No es software ni una computadora, aunque sirve para diseñar un procesador por ejemplo (si quisieras). Nosotros lo vemos porque luego queremos ver el diseño del hw de un procesador y ENTENDERLO

*profe las etiquetas de un dato, referencia al registro de memoria (el numero de registro)***

una aclaración antes: si bien el registro es una memoria interna del procesador evitamos relacionar la palabra registro con memoria para no confundir registros del procesador con la memoria principal.
Dicho esto, la etiqueta hace referencia a una dirección de memoria principal
Sería como es un  int cant;   en JAVA. Para vos cant es de tipo int, y es una variable del programa. QUe está en memoria. Usás cant para hacer referencia a la variable. etiqueta sería su analogía o correspondencia a mas bajo nivel que JAVA, a nivel de lenguaje ensamblador.
Las etiquetas en lenguaje ensamblador pueden tambien (como segundo ejemplo) indicar un bloque de código del programa, así como en java a los métodos le ponés nombres.  En lenguaje ensamblador se mantiene la semántica de la etiqueta, porque sigue siendo una direccion de memoria principal (en este segundo ejemplo, la dirección de memoria sería donde están las instrucciones)

**es por esto que se etiqueta un programa con main:**

Claro. Tambien lo hace automaticamente el compilador cuando pasa de JAVA a codigo ensamblador o de C a codigo ensamblador (el pasito anterior a generar codigo máquina). SI a un método lo llamás calcular_area() el compilador al generar el código ensamblador equivalente generará una etiqueta llamada
calcular_area:





