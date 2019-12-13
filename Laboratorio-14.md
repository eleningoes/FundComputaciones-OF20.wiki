## **Universidad Técnica Particular de Loja**
## **Laboratorio 14 "2do Bimestre"**
## **Nombre:** Lenin Toledo
## **Fecha:** 12/12/2019
**3.10.2 Ciclos**
![22b](https://raw.githubusercontent.com/Programacion-oct19-feb20/practica02-eleningoes/master/Imagen%201..bmp)
![Pruebas de escritorio](https://raw.githubusercontent.com/Programacion-oct19-feb20/practica02-eleningoes/master/Imagen%202..bmp)

**23. Escriba instrucciones Para individuales para los siguientes casos:**

a) Al usar un contador i que tiene valor inicial de 1, un valor ﬁnal de 20 y un incremento de 1.

Inicio

i,i[0-n]

Para(i<_1,20,1)Haga

<<"El numero es" +i

Fin_Para

Fin

b) Al usar un contador icuenta que tiene un valor inicial de 1, un valor ﬁnal 20 y un incremento de 2. 

Inicio

icuenta,i[0-n]

Para(icuenta<_1,20,2)Haga

<<"El numero es" +i

Fin_Para

Fin

c) Al usar un contador j que tiene un valor inicial de 1, un valor ﬁnal de 100 y un incremento de 5.

Inicio

j,j[0-n]

Para(j<_1,100,5)Haga

<<"El numero es" +j

Fin_Para

Fin

d) Al usar un contador icuenta que tiene valor inicial de 20, un valor ﬁnal de 1 y un incremento de -1.

Inicio

icuenta,i[0-n]

Para(icuenta<_20,1,-1)Haga

<<"El numero es" +icuenta

Fin_Para

Fin 

e) Al usar un contador icuenta que tiene valor inicial de 20, un valor ﬁnal de 1 y un incremento de -2. 

Inicio

icuenta,i[0-n]

Para(icuenta<_20,1,-2)Haga

<<"El numero es" +icuenta

Fin_Para

Fin

f ) Al usar un contador cuenta que tiene valor inicial de 1.0, un valor ﬁnal de 16.2 y un incremento de 0.2. 

Inicio

i,d[0-n]

Para(i<_1.0,16.2,0.2)Haga

<<"El numero es" +i

Fin_Para

Fin

g) Al usar un contador xcnt que tiene valor inicial de 20.0, un valor ﬁnal de 10.0 y un incremento de -1.

Inicio

xcnt,d[0-n]

Para(xcnt<_20.0,10.0,-1)Haga

<<"El numero es" +xcnt

Fin_Para

Fin

**25. Determine el valor de la variable total despu´es que se ejecuta cada uno de los siguientes ciclos.**
![](https://raw.githubusercontent.com/Programacion-oct19-feb20/practica02-eleningoes/master/Imagen%205.bmp)

a) _total_<-10

b) _total_<-1024

c) _total_<-75

d) _total_<-40

e) _total_<-40320

f) _total_<-0.03125

**27. Escriba un algoritmo que calcule y visualice el mas grande, el mas pequenio y la media de N numeros. El valor de N se solicitara al principio del algoritmo y los numeros seran introducidos por el usuario.** 

**Entrada: 123235**
 
**Salida: Media: 2.66, Mayor: 5, Menor:1**

Inicio

a,b,c,d,limite,d[0-n]

a<_0,b<_0,c<_99999999999,d<_0

<<"Ingrese el limite de numeros que desea"

>>limite

Para(i<_1,limite,1)haga

<<"Ingrese el numero que desee:"
>>a


Si(n>b)entonces

n=c

Sino

si(n<c)entonces

n=c

Finsi

FinSi

d<_(n+d)limite

FinPara

<<"Salida: Media:" +d", Mayor:"+b", Menor:"+c

Fin

**29. Calcule el factorial de un numero leıdo utilizando las sentencias Mientras que y Para. Entrada: 5 Salida: 120**

Inicio

a,b,c,d,i[o-n]

a<_1,c<_1

<<"Ingrese el valor del factorial que desea"

>>b

Mientras(a<=b)hacer

   Para(d<_1,5,1)haga

     c=d*c

   FinPara

FinMientras

<<"Entrada: " +b"Salida: "+c

Fin

**36. Construya un algoritmo que reciba como datos de entrada n numeros enteros y regrese como dato de salida el mayor de estos numeros. Entrada: 46273 Salida: El numero mayor es: 7**

Inicio

b,c,d,limite,d[0-n]

b<_0

<<"Ingrese el limite de numeros que desea"

>>limite

Para(i<_1,limite,1)haga

<<"Ingrese el numero que desee:"

>>a


Si(n>b)entonces

n=b

FinSi

FinPara

<<"Entrada: " +limite", Mayor es:"+b"

Fin




