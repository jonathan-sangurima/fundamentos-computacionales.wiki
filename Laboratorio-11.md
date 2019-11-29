## Nombres:
_*Jonathan Sangurima*_

# Dependiendo_De

### **Ejercicio 1**

ºSe desea realizar una miniespecificación que escriba los nombres de los dias de la semana en funcio del valor de una variable DIA introducida por teclado.

Inicio
      //
      
        dia, lune, martes, miercoles, jueves, viernes, sabado, domingo, x(A-Z)(a-z), opt, i[0-n]
      
      //

        opt <-- 0

      //

        <<"Dia de la semana"

        <<"1: lunes"

        <<"2: martes"
 
        <<"3: miercoles"

        <<"4: jueves"

        <<"5: viernes"

        <<"6: sabado"

        <<"7:domingo"

      //

        Dependiendo_De

          Opcion 1:

              lunes <-- 1

                <<"El dia de la semana es :", lunes

          Fin

          Opcion 2:

              lunes <-- 2

                <<"El dia de la semana es :", martes

          Fin

          Opcion 3:

              lunes <-- 3

                <<"El dia de la semana es :", miercoles

          Fin

          Opcion 4:

              lunes <-- 4

                <<"El dia de la semana es :", jueves

          Fin

          Opcion 5:

              lunes <-- 5

                <<"El dia de la semana es :", viernes

          Fin

          Opcion 6:

              lunes <-- 6

                <<"El dia de la semana es :", sabado

          Fin

          Opcion 7:

              lunes <-- 7

                <<"El dia de la semana es :", domingo

          Fin

        Fin_Dependiendo_De

Fin

### **Ejercicio 2**

ºRealice una miniespecificación que permita determinar qué paquete se puede comprar una persona con el dinero que recibirá en diciembre, considerando lo siguiente:

Inicio

      //
 
         din, d[0-n], opt, i[0-n],

         paqA, paqB, paqC, paqD, d[0-n]

      //

         din <-- 0, opt <-- 0, paqA <-- 0, paqB <-- 0, paqC <-- 0, paqD <--0

      //

         <<"Ingresar el dinero que recibio"

         >> din

         <<"Ingresar tipo de paquete"

         >> opt

      //

         Dependiendo_De
         
             Opcion 1:

                 paqA <-- din = 50,000

             Fin

             Opcion 2:

                 paqB <-- din < 50,000 & >20,000

             Fin

             Opcion 3:

                 paqC <-- din < 20,000 & > 10,000

             Fin

             Sino

                 paqD <-- din < 10,000

      Fin_Dependiendo_De

Fin

   

          

            