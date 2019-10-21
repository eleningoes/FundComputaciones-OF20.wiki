# **Universidad Técnica Particular de Loja**
# **Tarea N3**
## **Nombre:** 
## Lenin Toledo
## **Fecha:**
## 14/10/2019
## Sistemas de numeración
Un sistema de numeración es un conjunto de símbolos y reglas que permi­ten representar datos numéricos. Los sistemas de numeración actuales son sistemas posicionales, que se caracterizan porque un símbo­lo tiene distinto valor según la posición que ocupa en la cifra.
## Sistema de numeración decimal:
El sistema de numeración que utiliza­mos habitualmente es el decimal, que se compone de diez símbolos o dígi­tos (0, 1, 2, 3, 4, 5, 6, 7, 8 y 9) a los que otorga un valor dependiendo de la posición que ocupen en la cifra: unidades, decenas, centenas, millares, etc.
El valor de cada dígito está asociado al de una potencia de base 10, número que coincide con la cantidad de símbolos o dígitos del sistema decimal, y un exponente igual a la posición que ocupa el dígito menos uno, contando desde la derecha.
## Sistema de numeración binario.
El sistema de numeración binario utiliza sólo dos dígitos, el cero (0) y el uno (1).
En una cifra binaria, cada dígito tiene distinto valor dependiendo de la posición que ocupe. El valor de cada posición es el de una potencia de base 2, elevada a un exponente igual a la posición del dígito menos uno. Se puede observar que, tal y como ocurría con el sistema decimal, la base de la potencia coincide con la cantidad de dígitos utilizados (2) para representar los números.
## Sistema de numeración octal
El inconveniente de la codificación binaria es que la representación de algunos números resulta muy larga. Por este motivo se utilizan otros sistemas de numeración que resulten más cómodos de escribir: el sistema octal y el sistema hexadecimal. Afortunadamente, resulta muy fácil convertir un número binario a octal o a hexadecimal.
En el sistema de numeración octal, los números se representan mediante ocho dígitos diferentes: 0, 1, 2, 3, 4, 5, 6 y 7. Cada dígito tiene, naturalmente, un valor distinto dependiendo del lu­gar que ocupen. El valor de cada una de las posiciones viene determinado por las potencias de base 8.
## Sistema de numeración hexadecimal
En el sistema hexadecimal los números se representan con dieciséis símbolos: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, A, B, C, D, E y F. Se utilizan los caracteres A, B, C, D, E y F representando las cantidades decima­les 10, 11, 12, 13, 14 y 15 respectivamente, porque no hay dígitos mayores que 9 en el sistema decimal. El valor de cada uno de estos símbolos depende, como es lógico, de su posición, que se calcula mediante potencias de base 16.
## Conversión de decimal a binario
Para hacer la conversión de decimal a binario, hay que ir dividiendo el número decimal entre dos y anotar en una columna a la derecha el resto (un 0 si el resultado de la división es par y un 1 si es impar).
La lista de ceros y unos leídos de abajo a arriba es el resultado.
Convertir 874 a binario.
***

Dividir 874 entre 2  cociente 437  residuo 0
Dividir 437 entre 2 cociente 218 residuo 1
Dividir 218 entre 2 cociente 109  residuo 0
Dividir 109 entre 2 cociente 54  residuo 1
Dividir 54 entre 2  cociente 27  residuo 0
Dividir 27 entre 2  cociente 13  residuo 0
Dividir 13 entre 2 cociente 6  residuo 1
Dividir 6 entre 2  cociente 3  residuo 0
Dividir 3 entre 2 cociente 1  residuo 1
Como el cociente es menor a 2 entonces forma parte de la cantidad siendo la cifra más a la izquierda, colocando los residuos de abajo hacia arriba en posiciones de izquierda a derecha, quedando 1101001010.
Convertir 70080 a binario.
70080 / 2 = 35040;  residuo 0
35040 / 2 = 17520; residuo 0
17520 / 2 = 8760; residuo 0
8760 / 2 = 4380; residuo 0
4380 / 2 = 2190; residuo 0
2190 / 2 = 1095; residuo 0
1095 / 2 = 547; residuo 1
547 / 2 = 273; residuo 1
273 / 2 = 136; residuo 1
136 / 2 = 68; residuo 0
68 / 2 = 34; residuo 0
34 / 2 = 17; residuo 0
17 / 2 = 8; residuo 1
8 / 2 = 4; residuo 0
4 / 2 = 2; residuo 0
2 / 2 = 1; residuo 0
Como el cociente es menor a 2 se toma como el primer dígito de la cantidad en binario que es 10001000111000000
## Conversión de binario a decimal
Veamos cómo funciona este método, tomando como ejemplo el número binario 1000011011. Empezamos a contar de derecha a izquierda, y vamos colocando los valores 0 y 1 según las potencias de dos que nos interesa sumar. Una vez hecha la suma de las potencias que tienen valor 1 ya sabemos cuál es el valor de nuestro binario.
1000011011
1                1×2^9                              1×512
0                0×2^8                              0×256
0                0×2^7                              0×128
0                0×2^6                              0×64
0                0×2^5                              0×32
1                0×2^4                               1×16
1                0×2^3                              1×8
0                0×2^2                              0×4
1                0×2^1                              1×2
1                0×2^0                              1×1
=512+0+0+0+0+16+8+0+2+1=539
11101
1             1×2^4              1×16
1             1×2^3              1×8
1             1×2^2              1×4
0             0×2^1              0×2
1             1×2^0              1×1 
=16+8+4+0+1=29
Las posibles combinaciones al sumar dos bits son

0 + 0 = 0
0 + 1 = 1
1 + 0 = 1
1 + 1 = 10
      


100110101
+11010101
= 1000001010

  001101
+100101
=110010 
Operamos como en el sistema decimal: comenzamos a sumar desde la derecha, en nuestro ejemplo, 1 + 1 = 10, entonces escribimos 0 en la fila del resultado y llevamos 1 (este "1" se llama arrastre). A continuación, se suma el acarreo a la siguiente columna: 1 + 0 + 0 = 1, y seguimos hasta terminar todas las columnas (exactamente como en decimal).
## Resta de números binarios
El algoritmo de la resta en binario es el mismo que en el sistema decimal. Pero conviene repasar la operación de restar en decimal para comprender la operación binaria, que es más sencilla. Los términos que intervienen en la resta se llaman minuendo, sustraendo y diferencia.

Las restas básicas 0-0, 1-0 y 1-1 son evidentes:
0 - 0 = 0
1 - 0 = 1
1 - 1 = 0
0 - 1 = no cabe o se pide prestado al próximo.
La resta 0 - 1 se resuelve, igual que en el sistema decimal, tomando una unidad prestada de la posición siguiente: 10 - 1 = 1 y me llevo 1, lo que equivale a decir en decimal, 2 - 1 = 1. Esa unidad prestada debe devolverse, sumándola, a la posición siguiente. Veamos algunos ejemplos:
Restamos 17 - 10 = 7 (2=345)          Restamos 217 - 171 = 46 (3=690)
      10001- 01010= 01111                                     1011001-10101011= 00101110    
## Producto de números binarios
El algoritmo del producto en binario es igual que en números decimales; aunque se lleva cabo con más sencillez, ya que el 0 multiplicado por cualquier número da 0, y el 1 es el elemento neutro del producto.

Por ejemplo, multipliquemos 10110 por 1001:
           10110*1001 =       
           10110               
           00000                
           00000                
           10110=                        
           11000110
            
           10110*1001=                             
           10110               
           00000                
           00000                
           10110=                
           11000110
## División de números binarios
La división en binario es similar al decimal; la única diferencia es que, a la hora de hacer las restas, dentro de la división, éstas deben ser realizadas en binario.
Ejemplo
Dividir 100010010 (274) entre 1101 (13):
 100010010 /1101
 =010101    
Residuo
       00001
100010010/1101
=010101
Residuo
       00001
 

