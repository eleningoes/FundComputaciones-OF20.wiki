MINI ESPECIFICACION
djleiva2000 edited this page on 27 Oct 2019 · 1 revision
//Area de un triangulo
inicio
b(d[n-n]),al(d[n-n]),a(d[n-n]);
b<-0,al<-0,a<-;
<<"ingrese la altura del triangulo";
>> al;
<< "ingrese la base del triangulo";
>> b;
a<- b*al/2;
>> "el area del triangulo es: ",a;
Fin
Ejercicio área del triangulo en pseint


Longitud de circunferencia
inicio
r(d[n-n]),p(d[n-n]),l(d[n-n]) ;
    r<-0,p<-0,l<-;
<< "ingrese el radio de la circunferencia";
>> r;
p<-3.1416;
l<-2*p*r;
<< "la longitud de la circunferencia es :",l;
Fin
ejercicio de la longitud de una circunferencia en pseint


//Volumen de un cono
inicio
g(d[n-n]),alt(d[n-n]),ra(d[n-n]),p(d[n-n]),v(d[n-n]),r(d[n-n]);
g<-0, alt<-0, ra<-0, p<-0, v<-0, r<-0
<< "ingrese la generetriz del cono";
>> g;
<< "ingrese el radio del cono";
>> ra;
p<-3.1416;
r<-(g*g-ra*ra);
alt<-rc(r);
v<-(p*r*r*alt)/3;
<< "el volumen del cono es :",v;
FinProceso
ejercicio volumen de un cono en pseint
 �

//Conexión de servidores
inicio
 serv(i[0-n]),conec(i[0-n]) ;
 serv<-0,conec<-0;
<< Sin Saltar"el numero de servidores es:  ";
>> serv;
conec<-serv*(serv-1)/2;
<< Sin Saltar"el numero de conectores es: ", conec;
Fin
Ejercicio de conexión de servidores en pseint


//Contaminación en metros cúbicos
inicio
    mill(d[n-n]),mcc(d[n-n]),m(d[n-n]);
    mill<-0, mcc<-0,m<-0;
    << "ingrese en millones";
    >> mill;
    mill<-1000000;
    mcc<-4*175*mill;
    m<-4*175;�
    << Sin Saltar "la contaminación es de: ",mcc ;�
    << " ";
    <<Sin Saltar "la contaminación es de: ",m," ","millones";�
fin
Ejercicio de contaminación en metros cúbicos en pseint


//Resistencia de circuitos
inicio
r1(d[n-n]),r2(d[n-n]),rt(d[n-n]);
    r1<-0,r2<-0,r3<-0;
<<"ingresar primer resistor";
>> r1;
<< "ingresar segundo resisitor";
>> r2;
rt<-1/((1/r1)+(1/r2));
escribir Sin Saltar"la resistencia total es de: ",rt," ", "Ω";�
fin
Ejercicio de resistencia de circuitos en pseint


//Area de un trapecio
Inicio
    at(d[n-n]),a(d[n-n]),p(d[n-n]),rma(d[n-n]),rme(d[n-n]),g(d[n-n]),gra(d[n-n]);
    at<-0,a<-0,p<-0,rma<-0,rme<-0,g<-0,gra<-0;�
<< "ingrese el radio mayor";
>> rma;
<< "ingrese radio menor";
>> rme;
<< "ingrese grados";
>> g;
p<-3.1416;
gra<- 360;
a<- (rma*rma-rme*rme);
at<- p*(a)*g/gra;
<< "el area total es de :",at;
fin
Ejercicio de area de un trapecio en pseint
 �

// Calcular el valor presente
inicio
    cap(d[n-n]),t(d[n-n]),n(d[n-n]),vp(d[n-n]) ;
    cap<-0,t<-0,n<-0,vp<-0�
<< "ingrese el capital";
>> cap;
<< "ingrese los anios";
>> n;
t<-7/100;
vp<-cap/(1+t)^n;
<< "el valor presente es: ",vp;�
fin
Ejercicio de calcular el valor presente


//Ciframiento de digitos
Inicio
    d(d[n-n]),n(d[n-n]),c(d[n-n]),a(d[n-n])  ;
d<-0,n<-o,c<-0,a<-0;
<<"ingrese un digito";
>> d;
<< "ingrese el numero de posiciones";
>> n;
a<-(d+n);
c<-(a * 1) MOD 10 ;

<< "la encrptacion es: ",c;�
fin
Ejercicio de ciframiento de digitos en pseint
