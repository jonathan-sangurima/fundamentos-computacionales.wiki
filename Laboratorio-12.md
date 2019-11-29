## Nombres:
_*Jonathan Sangurima*_

### Mientras-que

## Desarrollar la miniespecificación y prueba de escritorio de los siguientes ejercicios utilice la estructuras Mientras-que: 

**Diseñe una miniespecificación que dé como salida todos los números pares del 2 al 100. Presentar cada número.**

Inicio

      //

        lim, cont, par, i[0-n]

      //

        lim <-- 0, cont <-- 0, par <-- 0

      //

        <<"Ingrese el limite"

        >> lim

      //

        Mientras( cont <= lim ) hacer

            Si((cont % 2) == 0)entonces

                <<"El numero:"; + cont, " es par"

            Fin_Si

            cont <-- cont + 1

        Fin_Mientras

Fin

**Diseñe una miniespecificación  que dé como salida número en orden invertido del 25 al 0. Presentar cada número**


Inicio

      //

        lim, cont, i[0-n]

      //

        lim <-- 0, cont <-- 0

      //

        <<"Ingrese el limite"

        >> lim

      //

        Mientras( cont >= lim ) hacer

            << cont

            cont <-- cont - 1

        Fin_Mientras

Fin

**Diseñe una miniespecificación para Encontrar el número mayor de N números que ingrese el usuario. **

Inicio

      //

        lim, num, i[0-n]

      //

        lim <-- 0, num <-- 0

      //

        <<"Ingrese el limite"

        >> lim

        <<"Ingrese el numero"

        >> num

      //

        Mientras( cont < lim ) hacer

            cont <-- cont + 1

            num<-- num + cont

              <<"El número mayor es :", + num

        Fin_Mientras

Fin

**Diseñe una miniespecificación para resolver lo siguiente: Un vendedor ha realizado N ventas y desea saber cuántas fueron por 10,000 o menos, cuántas fueron por más de 10,000 pero por menos de 20,000, y cuánto fue el monto de las ventas de cada una y el monto global. Realice un algoritmo para determinar los totales. **

Inicio

      //

        lim, cont,venta, ventas1, ventas2, subTotal1, subTotal2, total, i[0-n]

      //

        lim <-- 0, cont <-- 0, ventas <-- 0, ventas1 <-- 0, ventas2 <--0, subTotal1 <--0, subTotal2 <--0, total <-- 0

      //

        <<"Ingrese el limite"

        >> lim

      //

        Mientras( cont < lim ) hacer

            <<"Ingrese el valaor de ventas"

            >> ventas
  
            Si(ventas  <= 10000) entonces

                ventas1 <-- ventas1 + 1

                subTotal1 <-- subTotal1 + ventas

            Sino

                Si((ventas > 10000) && (vents <= 20000)entonces

                    ventas2 <-- venta2 + 1

                    subTotal2 <-- subTotal2 + ventas

                Fin_Si

            Fin_Si

            total <-- subtotal1 + subtotal2

            cont <-- cont + 1

        Fin_Mientras

        <<"El valor de ventas de 0 a 10000 es:", subtotal1

        <<"El valor de ventas de 10001 a 20000 es:", subtotal2

        <<"El valor total de las ventas es :", total

Fin

**Realice una miniespecificación para leer las calificaciones de N alumnos y de- termine el número de aprobados y reprobados.**

Inicio

      //

        lim, cont, i[0-n], nota, d[0-n], alum, x(A-Z)(a-z)

      //

        lim <-- 0, cont <-- 0, nota <-- 0

      //

        <<"Ingrese el limite"

        >> lim

        <<"Ingrese el nombre de alumno"

        >> alum

        <<"Ingrese la nota del alumno"

        >> nota

      //

        Mientras( cont < lim ) hacer
 
            Si((nota >= 14) && (nota <= 20))entonces

                 <<"El alumno:", alum "esta aprobado"

            Sino

                 Si((nota >=0) && (nota <=13.99))entonces

                     <<"El alumno:", alumn "esta reprobado"

                 Fin_si 

            Fin_Si

              cont <-- cont + 1

        Fin_Mientras

Fin

**Del Libro de Mancilla, pág. 197, desarrollar los siguientes ejercicios:**
**Realizar en PSINT —> Pág. 190, ejercicios: 3.125, 3.126, 3.127**


