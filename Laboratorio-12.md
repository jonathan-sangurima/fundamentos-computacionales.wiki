## Nombres:
_*Jonathan Sangurima*_

### Mientras-que

## Desarrollar la miniespecificación y prueba de escritorio de los siguientes ejercicios utilice la estructuras Mientras-que: 

**Diseñe una miniespecificación que dé como salida todos los números pares del 2 al 100. Presentar cada número.**

Inicio

      //

        lim, cont, par, i[0-n]

      //

        lim <-- 0; cont <-- 0, par <-- 0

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

        lim <-- 0; cont <-- 0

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

        lim <-- 0; num <-- 0

      //

        <<"Ingrese el limite"

        >> lim

        <<"Ingrese el numero"

        >> num

      //

        Mientras( cont < lim ) hacer

            cont <-- cont + 1

            num<-- num -+- cont

              <<"El número mayor es :", + num

        Fin_Mientras

Fin
