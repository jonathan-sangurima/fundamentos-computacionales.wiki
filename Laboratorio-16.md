## Nombres:
_*Jonathan Sangurima*_

### 11. Escriba un algoritmo que calcule la suma de los elementos de la diagonal principal de una matriz n × n.

**Entrada:**

1 2 3 4

5 1 6 7

8 9 1 1

2 3 4 1

**Salida:** 

_La suma de los elementos de la diagonal principal es 4._

Inicio

     //
  
       i,j,sum,i[0-n]

       A[n,n],i[0-n]

     //

       Para( i <- 0 ; i < n ;i++) hacer

           <<”Ingrese los elementos de la fila:“, +i

                 Para ( j <- 0; j < n ; j++) hacer

	              <<”Ingrse el elemnto en la posición:”, +i ”," +j

	              >>A[i,j]

                 Fin_Para

       Fin_Para

       Para(i <- 0; i < n; i++) hacer

            Para( j <- 0; j < n; j++) hacer

	          Si(i==j)entonces

		       sum <- sum + A[i,j]

	          Fin_Si

            Fin_Para

       Fin_Para 

          <<”La suma de los elementos es:”, +sum
Fin


### 12. Escriba un algoritmo que permita sumar el n´umero de elementos positivos y negativos de una matriz de m × n.

**Entrada:**

−1 2 3 4

5 −1 6 7

8 9 −1 1

2 3 4 −1

**Salida:**

_La suma de los Números Positivos es 54._

_La suma de los Números Negativos es −4._


Inicio
     //
       sumP, sumN, i, j, i[0-n] 
     //
       sumP <-0, sumN <-0, i <-0, j <-0

       M[n,n],i[0-n]
     //
       Para(i <-0; i <n; i++)hacer

           <<”Ingrese los elementos de la fila “,+i

           Para(j<-0, j<n;j++)hacer

	      <<”Ingrse el elemnto en la posición:”, +i  “,” +j

	      >>M[i,j]

           Fin_Para

       Fin_Para

       Para(i <- 0; i < n; i++) hacer

          Para(j<-0;j<n;j++) hacer

	      Si(matriz[i,j]>0)entonces

		  sumP <- sumP + M[i,j]

              Sino

		  sumN <- sumN + M[i,j]

	      Fin_Si

         Fin_Para

     Fin_Para

         <<”La suma de los números Positivos es:“, +sumP

         <<”La suma de los números negativos es:“, +sumN

Fin

### 15. Una matriz m × m es simetrica si sus elementos satisfacen aij= aji a un algoritmo que determine si una matriz es o no simetrica.

**Entrada:**

1 2 3 4

2 1 2 3

3 2 1 2

4 3 2 1

**Salida: **

_La matriz SI es simetrica._

Inicio

     //
 
       i,j, i[0-n]

       M[n,n],i[0-n]

     //

       Para( i <-0 ; i < n ; i++) hacer

          <<”Ingrese los elementos de la fila:“, +i

              Para ( j <- 0; j < n ; j++) hacer

	          <<”Ingrese el elemento en la posición:”, +i  “,” +j

	          >>A[i,j]

              Fin_Para

       Fin_Para

       Para(i <- 0; i < n; i++) hacer

            Para(j < -0; j < n; j++) hacer

                 Si( M[i] == M[j] ) entonces

	              <<"La Matriz si es simétrica"

	         Sino

		      <<"La Matriz no es simétrica"

                 Fin_Si

            Fin_Para 

       Fin_Para

Fin