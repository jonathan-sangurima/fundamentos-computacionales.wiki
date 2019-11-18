## Nombres:
_*Jonathan Sangurima*_

### 21.Realice la siguientere presentacion del siguiente dominio.

clave==[(5)(A-Z)(a-z),(8)((o-n)(¡3,¡5,¡7))]

### 22.Resuelva la suguiente expresion paso a paso por orden de precedencia.

{¬[(10/2)v(20*30(5+15-2)>2*4)]^[3^2 >4^3]}

{¬[(5) v (600(18) > 8)]^[9 > 64]}

{¬[(5) v (10800)] > 8}^ [ F ]}

¬[ V ] ^ [ F ]

[ F ] ^ [ F ]

[ F ]



### 23.Indentifique las variables del siguiente enunciado y desarrollar, algoritmos orientado a datos, miniespecificaciones y prueba de escritorio del siguiente ejercicio.

Inicio
   
      //Declaracion de variables

        cant, d[0-n], descuento, d[0-n]

      //Inicializacion de variables

        cant <--0, descuento <-- 0

      //Entrada de datos

        <<"Ingresar la cantidad de libros que desea comprar"
  
        >> cant

      //Salida

        Si((cant > 5)&(cant < 9)&(cant > 10))entonces
         
           Si(cant > 5)&(canta < 9)entonces 

             <<"El descuento es:",tipoCliente -4%
       
           Sino

             <<"No hay descuento"

           Fin_si

        Sino

           Si(cant > 10)entonces

             <<"El descuento es:", tipoCliente -8%

           Sino

             <<"No hay descuento"
   
           Fin_si

  Fin



### 24.Analice, desarrolle la miniespecificacion y realice la prueba de escritorio para el siguiente ejercicio.

Inicio
   
      //Declaracion de variables

        alum, d[0-n], pagoAlum, d[0-n], costo, d[0-n]

      //Inicializacion de variables

        alum <--0, pagoAlum <-- 0, costo <--0

      //Entrada de datos

        <<"Ingresar el numero de alumnos"
  
        >> alum
       
      //Proceso

        pagoAlum <-- alum * costo

      //Salida

        Si(alum >= 100)entonces

          <<"El pago de cada alumno:",alum * 65,"es:",pagoAlum
       
        Si(alum >=50 &<=99)entonces

          <<"El pago de cada alumno:",alum * 70,"es:",pagoAlum

        Si(alum >=30 & <=49)entonces

          <<"El pago de cada alumno:",alum * 95,"es:",pagoAlum

        Si(alum <=30)entonces

          <<"El pago de cada alumno es:",4000
   
        Fin_si

  Fin

### 25.Analice, desarrolle la miniespecificacion y realice la prueba de escritorio para el siguiente ejercicio.


Inicio
   
      //Declaracion de variables

        num, i[0-n], par, i[0-n], impar, i[0-n]

      //Inicializacion de variables

        num <--0, par <-- 0, impar <--0

      //Entrada de datos

        <<"Ingresar el numero a verificar"
  
        >> num

      //Salida

        Si((num % 2 == 0)entonces

          <<"El numero es par"

            Si(num > 0)entonces

              <<"El numero es positivo"

            Sino

              <<"El numero es negativo"
       
        Sino

          <<"El numero es impar"

   
        Fin_si

  Fin

