## Nombres:
_*Jonathan Sangurima*_


### Ejercicio 23

a) Para(i <-- 1, i <= 20, i++)hacer

b) Para(i <-- 1, i <= 20, i <-- i + 2)hacer

c) Para(j <-- 1, j <= 100, j <-- j + 5)hacer

d) Para(i <-- 20, i >= 1, i <-- i - 1)hacer

e) Para(i <-- 20, i >= 1, i <-- i - 2)hacer

f) Para(i <-- 1.0, i <= 16.2, i <-- i + 0.2)hacer

g) Para(xcont <-- 20.0, i >= 10.0, i <-- i -2.0)hacer


### Ejercicio 25


a) total <-- 55

b) total <-- 1.024

c) total <-- 75

d) total <-- 40

e) total <-- 40.320

f) total <-- 0,125


### Ejercicio 27


Inicio

    //a, b, c, d, e, f, i[0-n]

    //a <-- 0, b <-- 0, c <-- 99999999, d <-- 0, e <-- 0,f <-- 0

    //<<"Ingrese la cantidad de numeros que desea"

      >> a

    //Para(i <-- 1, i <= a, i++)hacer

        <<"Ingrese el numero"

        >> d

        Si(d > b)entonces 

              b <-- d

        Sino

              Si(d < c)entonces

                  c <-- d

              Fin_Si

        Fin_Si

          e <- e + d

      Fin_Para

         f <-- e / a

      <<"El numero mayor es :", +b, "y el numero menor es:", +c, "y la media es :"; +f

Fin  


### Ejercicio 29


    //lim, num, i, fact, a,  i[0-n]

    //lim <-- 0, num <-- 0, fact <-- 0, a <-- 1

    //<<"Ingrese el limite de los numeros"

      >> lim

    //Para(i <-- 1, i <= lim, i++)hacer

          <<"Ingrese el numero"

          >> n

            Para(i <-- 1, i <= lim, i ++)hacer
            
                Para(j <-- i + 1, j < n, j ++)hacer
                
                    <<"Ingrese el numero"

                    >> num

                        Mientras(a <= num) hacer

                          fact <-- fact * a

                          a <-- a + 1

                        Fin_Mientras

                Fin_Para

            Fin_Para

Fin  


### Ejercicio 36


Inicio

    //lim, b, num, i[0-n]

    //lim <-- 0, b <-- 0, num <-- 0, 

    //<<"Ingrese la cantidad de numeros que desea"

      >> lim

    //Para(i <-- 1, i <= lim, i++)hacer

        <<"Ingrese el numero"

        >> num

        Si(num > b)entonces 

              b <-- num

        Fin_Si

      Fin_Para


      <<"El numero mayor es :", +b

Fin

