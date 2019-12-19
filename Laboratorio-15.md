## **Universidad Técnica Particular de Loja**
## **Laboratorio 15 "2do Bimestre"**
## **Nombre:** Lenin Toledo
## **Fecha:** 19/12/2019

## 4.4 Ejercicios propuestos
**1. Realice un algoritmo que lea un vector de N valores enteros y, sin usar vectores auxiliares, invierta el contenido de este y muéstrelo.**
**Entrada: A = [4 ,2,6,3,7,2]. Salida: El vector invertido es [2,7,3,6,2,4].**

Inicio

lim,b,i,i[o-n]

lim<_0,b<_0, i<_0

<<"Ingrese el límite: "

>>lim

Z [lim] ,i[0-n]

Para (i<_0, i<lim, i++)hacer

<<"Ingrese el elemento" +i

>>Z[i]

Fin_Para

Para (b<_n, b==0, b=b-1)hacer

>>Z[b]

Fin_Para

Fin

**2. Dado una serie de notas de alumnos, almacenelas en un vector, calcule la media y determine cuantos alumnos superan la media y cuantos están por debajo de esta.**
**Entrada: A = [4 .4,2.2,4.6,3.1,5.0,2.1]. Salida: 3 notas que superan la media; 3 notas están por debajo de esta.**

Inicio

lim,b,i,sum,c,d,i[o-n],media,d[0-n]

lim<_0,b<_0,i<_o,media<_0,sum<_0,c<_0,d<_0

<<"Ingrese el límite: "

>>lim

Z [lim] ,i[0-n]

Para (i<_0, i<lim, i++)hacer

<<"Ingrese el elemento" +i

>>Z[i]

sum = suma + Z[i]

Fin_Para

media = sum/lim

Para (b<_0, b>lim, b++)hacer

>>Z[b]

Si(Z[b]>=media)entonces

c = c +1 
 
Sino

d = d + 1
 
Fin_si

Fin_Para

<<"Un total de" +c,"superaron la media y un total de" +d,"no superaron la media"
 
Fin

**6. Dado un arreglo unidimensional y un numero, muestre los elementos que son mayores que este numero.**
**Entrada: A = [4 ,2,6,3,7,2], x = 4. Salida: Los elementos mayores que 4 son 6,7.**

Inicio

lim,b,i,d,c,e,i[o-n]

lim<_0,b<_0,i<_0,c<_0,d<_0,e<_0

<<"Ingrese el límite: "

>>lim

<<"Ingrese la media de los números"

>>c

Z [lim] ,i[0-n]

Para (i<_0, i<lim, i++)hacer

<<"Ingrese el elemento" +i

>>Z[i]

Si(Z[i]>c)entonces

d = d + 1

F [d], i[0-n]

Para(e<_0, e<d, e++)hacer

F[d] = Z[i]

Fin_Para

Fin_Si

Fin_Para

<<"Los elementos mayores que" +c, "son" +F[d]

Fin

**7. Muestre el mínimo elemento de un arreglo dado. Entrada: A = [4 ,2,6,3,7,2]. Salida: El elemento mínimo es 2.**

Inicio

lim,b,i,c,i[o-n]

lim<_0,b<_0,i<_0,c<_99999999

<<"Ingrese el límite: "

>>lim

Z [lim] ,i[0-n]

Para (i<_0, i<lim, i++)hacer

<<"Ingrese el elemento" +i

>>Z[i]

Si(Z[i]<c)entonces

c=Z[i]

Fin_Si

Fin_Para

<<"El elemento mínimo es" +c

Fin

