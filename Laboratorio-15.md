## Nombres:
_*Jonathan Sangurima*_

## Pregunta 1

  Inicio

    //

       n,apro,repro,  i[0-n] aux, prom, d[0-n]

    //

      n <-- 0, apro <-- 0, repro <-- 0, aux <-- 0, prom <-- 0

    //

      <<"Ingrese el limite de notas

      >> n

      A[n] i[o-n]

      Para(i <-- 0, i < n, i++)hacer

          <<"Ingrese la nota"

          >> A[i]

      Fin_Para

      Para(i <-- 0, i <= n, i++)hacer

          

          Para(i <-- A[i], i <= n, i <-- i -1)hacer

             aux <-- aux + A[i]

             prom <-- aux / n

             Si (A[i] > prom) entonces

                  apro <-- apro + 1

             Sino

                  repro <-- repro +a 1

             Fin_Si

          Fin_Para

          <<+apro, ""notas superan la media;", +repro," motas estan por debajo de esta"     

      Fin_Para

Fin

## Pregunta 2

Inicio

    //

      x, n, mayor, i[0-n]

    //

      x <-- 4, n <-- 0, maoyr <--0

    //

      <<"Ingrese el limite de numeros

      >> n

      A[n] i[o-n]

      Para(i <-- 0, i < n, i++)hacer

          <<"Ingrese el numero"

          >> A[i]

      Fin_Para

      Para(i <-- 0, i <= n, i++)hacer

           Si (A[i] > x) entonces

              mayor <-- A[i]

              << +A[i]

           Fin_Si

      Fin_Para

      << "Los numeros mayores son:"; + A[i]

Fin

## Pregunta 6

Inicio

    //

      x, n, mayor, i[0-n]

    //

      x <-- 4, n <-- 0, maoyr <--0

    //

      <<"Ingrese el limite de numeros

      >> n

      A[n] i[o-n]

      Para(i <-- 0, i < n, i++)hacer

          <<"Ingrese el numero"

          >> A[i]

      Fin_Para

      Para(i <-- 0, i <= n, i++)hacer

           Si (A[i] > x) entonces

              mayor <-- A[i]

              << +A[i]

           Fin_Si

      Fin_Para

      << "Los numeros mayores son:"; + A[i]

Fin

 

## Pregunta 7


Inicio

    //

      n, c, i[0-n]

    //

      n <-- 0, c <-- 999999999

    //

      <<"Ingrese el limite de numeros

      >> n

      A[n] i[o-n]

      Para(i <-- 0, i < n, i++)hacer

          <<"Ingrese el numero"

          >> A[i]

      Fin_Para

      Para(i <-- 0, i <= n, i++)hacer

           Si (A[i] < c) entonces

              c <-- A[i]

           Fin_Si

      Fin_Para

      << "El elemento menor es:"; + A[i]

Fin
