## Nombres:
_*Jonathan Sangurima*_

## **_ºDel libro de Mancilla, pag 60 convertir los ejercicios desde el 3.7 al 3.15 en miniespecificaciones._**

## **3.7**

Inicio

      //Declaracion de variables

        base, i[0-n], area, i[0-n], altura, i[0-n]

      //Inicializacion de variables

        base <-- 0, altura <-- 0, area <-- 0 

      //Entrada de datos 

        <<"Ingresar el valor de area"

        >> area

        <<"Ingresar el valor de altura"

        >> altura

        << "Ingresar el valor de base"

        >> base

      //proceso

        area <-- (base * altura)/2

      //Salida

        <<"El area del triangulo es", +area

Fin
    
## **3.8**


Inicio

      //Declaracion de variables

        r, i[0-n], l, i[0-n], pi, d[0-n]

      //Inicializacion de variables

        r <-- 0, l <-- 0, pi <-- 0

      //Entrada de datos 

        <<"Ingresar el radio"

        >> r

        <<"Ingresar valor constante de pi"

        >> pi

      //proceso

        l <-- (2*pi*r)

      //Salida

        <<"La longitud de la circunferencia es", +l

Fin

## **3.9**

Inicio

      //Declaracion de variables

        g, i[0-n], r, i[0-n], pi, d[0-n], h, i[0-n], v, i[0-n]

      //Inicializacion de variables
    
        g <-- 0, r <-- 0, pi <-- 0, h <-- 0, v <--0

      //Entrada de datos 

        <<"Ingresar valor de radio"

        >> r

        <<"Ingresar valor de generatriz"

        >> g

        <<"Ingresar el valor constante de pi"

        >> pi

      //proceso

        h <-- ("raiz cuadrada de" g*g-r*r)

        v <-- (( pi*r*r*h)/3)

      //Salida
    
        <<"El volumen del cono es", +v

Fin

## **3.10**

Inicio

      //Declaracion de variables

        c, i[0-n], n, i[0-n]

      //Inicializacion de variables

        c <-- 0, n <-- 0
    
      //Entrada de datos 

        <<"Ingresar el numeros de servidores"
    
        >> n

      //proceso

        c <-- ( n*(n-1)/2)
    
      //Salida

        <<"Existe un numero de conecciones es", +n
    
Fin

## **3.11 **

Inicio

      //Declaracion de variables

        n, i[0-n], mCC, i[0-n]
    
      //Inicializacion de variables

        n <--0, mCC <--0
    
      //Entrada de datos 

        <<"Ingresar el numero de habitantes"

        >> n
    
      //proceso
 
        mCC <-- (4*175*n)
    
      //Salida

        <<"Una ciudad con un numero de =", n1,"millones de habitantes"

        <<"contamina ="mCC,"millones de metros cubicos de H2O"

           //Si n= 1 millon, 700 millones de metros cubicos de agua 

           //son contaminados

Fin

## **3.12**

Inicio

      //Declaracion de variables

        r1, i[0-n], r2, i[0-n], rt, i[0-n]
    
      //Inicializacion de variables

        r1 <-- 0, r2 <-- 0, rt <-- 0
    
      //Entrada de datos 

        <<"Ingresar resistencia 1"

        >> r1

        <<"Ingresar resitencia 2"

        >> r2
    
      //proceso
  
       rt <-- (1/((1/r1)+(1/r2)))
    
      //Salida

        <<"Para un circuito con dos resistores =",r1,",",r2

        <<"Conectado en paralelo, la resistencia total es", +rt
    
Fin

## **3.13**

Inicio

      //Declaracion de variables

        rMa, i[0-n], rMe, i[0-n], g, i[0-n], pi, d[0-n], a, i[o-n]
    
      //Inicializacion de variables

        rMa <-- 0, rMe <-- 0, g <-- 0, pi <-- 0, a <-- 0
    
      //Entrada de datos 

        <<"Ingresar el valor de radio mayor"

        >> rMa

        <<"Ingresar el valor de radio menor"

        >> rMe

        <<"Ingresar el valor contante de pi"

        >> pi

        <<"Ingresar el valor de grados"

        >> g
    
      //proceso

        a <-- (( pi*(rMa -rMe*rMe)*g)/360)
    
      //Salida

        <<"Para un trapecio de radio mayor y de radio menor iguales a =", +rMa,",",+rMe

        <<"Si el trapecio tiene una amplitud en grados de =",ag

        <<"El area del trapecio circular es igual a =", +a
    
Fin

## **3.14**

Inicio

      //Declaracion de variables

        c, i[0-n], k, i[0-n], t d[0-n], vP, i [0-n]
    
      //Inicializacion de variables

        c <-- 0, k <-- 0, t <-- 0, vP <-- 0
    
      //Entrada de datos 

        <<""Ingresar el valor de capital"

        >> c
 
        <<"Ingresar el numero de años"

        >> k
    
      //proceso

        t <-- (7/100)

        vP <-- ( c/(1+t)*k)
    
      //Salida

        <<"El valor presnete de la inversion es", +vP
    
Fin

## **3.15**

Inicio

      //Declaracion de variables

        d, i[0-n], n, i[0-n], c, i[0-n]
    
      //Inicializacion de variables

        d <-- 0, n <--0, c <-- 0
    
      //Entrada de datos 

        <<"Ingresar el valor de el digito"

        >> d
 
        <<"Ingresar el numero de desplazamiento aplicado"

        >> n
    
      //proceso

         c <--( d+n)mod10)
    
      //Salida

         <<"El digito de entrada",+d

         <<"Cifrado con el metodo del Cesar con desplazamiento",+d

         <<"El digito cifrado es",+c
    
Fin