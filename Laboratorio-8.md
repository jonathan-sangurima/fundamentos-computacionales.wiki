## Nombres:
_*Jonathan Sangurima*_

# EJERCICIOS PROPUESTO

## **3.10.1 Condicionales**

### 1.Ecriba instrucciones Si-Sino apropiadas para cada una de las siguientes condiciones:

**a)**

  Inicio

      Si(angulo == 90º)entonces

        <<"El ángulo es un ángulo recto"

      Sino

        <<"El ángulo no es un ángulo recto"

      Fin_si

  Fin

**b)**

  Inicio
      
      Si(temperatura > 100º)entonces

        <<"arriba del punto de ebullición del agua"

      Sino
        <<"abajo del punto de ebullición del agua"

      Fin_si

  Fin

**c)**

  Inicio  

      Si(numero es positivo)entonces
     
        <<"Sume al numero", + sumpos

      Sino
   
        <<"Sume al numero", +sumneg

      Fin_si

  Fin

**d)**

  Inicio

      Si(perdiente < 0.5)entonces
      
        <<"Fijar la variable flag en", 0

      Sino
    
        <<"Fijar la variable flag en", 1

      Fin_si

  Fin

**e)**

  Incio
      
      Si(edad > 18)entonces

        <<"La persona es mayor de edad"

      Sino

        <<"La persona es menor de edad"

      Fin_si

  Fin

**f)**

  Inicio

      Si(ingreso = F)entonces
 
        <<"Es una mujer"

      Sino

        <<"Es un hombre"

      Fin_si

  Fin

**g)**

  Inicio

      Si((voltios1 - voltios2) < 0.001)entonces

        <<"Fije la variable aprox en", 0

      Sino

        <<"Calcular el aprox como la distancia", (voltios1-voltios2)/2.0

      Fin_si

  Fin

**h)**

  Inicio

      Si(frecuencia > 60)entonces
 
        <<"La frecuencia es demaciado alta"

      Fin_si

  Fin

**i)**

  Inicio

      Si((temp1 - temp2)>2.4)entonces

        <<"Calcule error como", (temp1-temp2)*0.01

      Fin_si

  Fin

**j)**

  Inicio

      Si((teorico-experimental) >5 )entonces

        <<"Calcule error como", (teorico-experimental)*100/teorico

      Fin_si

  Fin

**k)**

  Inicio

      Si((x > y) & (z < 20))entonces

        <<"Lea un valor para p"

      Fin_si

  Fin

**l)**

  Inicio

      Si(distancia > 20 & <35)entonces

        <<"Lea un valor para tiempo"

      Fin_si

  Fin

### 2.Haga un algoritmo que dada una fecha entre 01/01/1990 al 31/12/2010, determine si es correcto o incorrecto.tenga en cuenta los años bisiestos.

  Inicio
   
      //Declaracion de variables

        dia, i[o-n], anio, i[0-n], mes, i[0-n]

      //Inicializacion de variables

        dia <--0, mes <-- 0, anio <-- 0

      //Entrada de datos

        <<"Ingresar el dia"
  
        >> dia

        <<"Ingresar el mes"

        >> mes

        <<"Ingresar el año"

        >> anio

      //Salida

        Si((dia/mes/anio >= 01/01/1990) & (<31/12/2010))entonces

          <<"La fecha ingresada en válida"

        Sino
 
          <<"La fecha ingresada no es válida"

        Fin_si

  Fin

**3.Haga un algoritmo que dado los numeros determine si uno ed divisor del otro.**

  Inicio
   
      //Declaracion de variables

        num1, i[0-n], num2, i[0-n]

      //Inicializacion de variables

        num1 <--0, num2 <-- 0

      //Entrada de datos

        <<"Ingresar el numero 1"
  
        >> num1

        <<"Ingresar el numero 2"

        >> num2

      //Salida

        Si((num1 / num2)==i )entonces

          <<"El numero menor es divisor del otro"

        Sino
 
          <<"El numero menor no es divisor del otro"

        Fin_si

  Fin

**4.Escriba un algoritmo para clacular el valor de la presio en libras por pulgada cuadrada (psi) de una onda descrita como sigue:**

Inicio
   
      //Declaracion de variables

        tiempo, i[0-n], presion, i[0-n]

      //Inicializacion de variables

        tiempo <--0, presion <-- 0

      //Entrada de datos

        <<"Ingresar el tiempo"
  
        >> tiempo

      //Salida

        Si(tiempo <= 35s)entonces

          <<"La presion es", 0.46t psi

        Si(tiempo > 35s)entonces

          <<"La presion es", 0.19t + 9.45 psi

        Fin_si

  Fin

**5.Construya un algoritmo que reciba como datos de entraa tres numeros enteros, y regrese como un dato de salida un mensaje que diga si esos tres numeros enteros pueden ser las medidas de los lados de un triangulo rectangulo.**

 Inicio
   
      //Declaracion de variables

        num1, i[0-n], num2, i[0-n], num3, i[0-n]

      //Inicializacion de variables

        num1 <--0, num2 <-- 0, num3 <-- 0

      //Entrada de datos

        <<"Ingresar el numero 1"
  
        >> num1

        <<"Ingresar el numero 2"

        >> num2

        <<"Ingresar el numero 3"

        >> num3

      //Salida

        Si(num1,num2,num3)entonces

          <<"No pueden ser los lados de un triangulo rectangulo"

        Fin_si

Fin

7.Escriba un algoritmo que le pida al usuario que introdusca dos numeros. Si el primer numero introducido es mayor que el segundo,el programa debera imprimir el mensaje......   
    
   Inicio
   
      //Declaracion de variables

        num1, i[0-n], num2, i[0-n]

      //Inicializacion de variables

        num1 <--0, num2 <-- 0

      //Entrada de datos

        <<"Ingresar el numero 1"
  
        >> num1

        <<"Ingresar el numero 2"

        >> num2

      //Salida

        Si(num1 > num2 )entonces

          <<"El numero uno es mayor"

        Sino
 
          <<"El numero uno es menor"

        Fin_si

  Fin  

### 8.La tolerancia de componentes críticos en un sistema se determina por la aplicación de acuerdo con la siguiente tabla:

  Inicio
   
      //Declaracion de variables

        tolerancia, d(0-n)

      //Inicializacion de variables

        tolerancia <--0

      //Entrada de datos

        <<"Ingresar el valor de tolerancia"
  
        >> tolelaracncia

      //Salida

        Si(tolerancia < 0.1)entonces

           <<"Exploración espacial"

        Sino
 
           Si(tolenrancia >= 0.1) entonces
              <<"Grado militar"
           Sino
              Si(tolerancia >=1 & tolerancia <10)entonces

                 <<"Grado comercial"
              Sino
                 Si(tolerancia >=10)entonces
                   <<"Grado de juguete"
                 Fin_si
              Fin_si
           Fin_si  
        Fin_si

  Fin 

### 10.Escriba un programa que lea tres enteros y emita un mensaje que indique si están o no en orden numerico.  

  Inicio
   
      //Declaracion de variables

        num1, i[0-n], num2, i[0-n], num3, i[0-n]

      //Inicializacion de variables

        num1 <--0, num2 <-- 0, num3 <-- 0

      //Entrada de datos

        <<"Ingresar el numero 1"
  
        >> num1

        <<"Ingresar el numero 2"

        >> num2

        <<"Ingresar el numero 3"

        >> num3

      //Salida

        Si(num1 > num2 > num3)entonces

          <<"Los numeros si estan en orden"

        Sino
 
          <<"Los numeros no estan en orden"

        Fin_si

  Fin 

### 11.Escriba una sentencia Si-Sino que califiqeu un entero en una de las siguientes categorias y escriba un mensaje adecuado:

  Inicio
   
      //Declaracion de variables

        numX

      //Inicializacion de variables

        numX <--0

      //Entrada de datos

        <<"Ingresar el numero X"
  
        >> numX

      //Salida

        Si((numX ><= 100)& >= 0 )entonces

          <<"El numero menor X califica en la categoria"

        Sino
 
          <<"El numero menor X no califica en la categoria"

        Fin_si

  Fin

### 14.Escriba un algoritmo que califique un entero leido del teclado de acuerdo a los siguientes puntos:











### 17.El costo de incripcion en un concurso de Algoritmia es de 100 000 pesos por inscripcion de la univeridad mas 5 000 pesos por cada alumno participante. Si la universidad se incribe con almenos 250 participantes, no se cobran los 100 000 pesos .......

  Inicio
   
      //Declaracion de variables

        alumnos, i[0-n],

      //Inicializacion de variables

        alumnos <--0

      //Entrada de datos

        <<"Ingresar el numero de alumnos"
  
        >> alumnos

      //Salida

        Si(alumnos < 250 )entonces

          <<"El costo es de", 5000 * alumnos + 100000

        Sino
 
          <<"El costo es de", 5000 * alumnos

        Fin_si

  Fin

### 18.Haga un programa que reciba como entrada tres numeros y diga si hay alguno que sea multiplo de los otros dos, en caso afirmativo debe decir cual es.

  Inicio
   
      //Declaracion de variables

        num1, i[0-n], num2, i[0-n], num3, i[0-n]

      //Inicializacion de variables

        num1 <--0, num2 <-- 0, num3 <-- 0

      //Entrada de datos

        <<"Ingresar el numero 1"
  
        >> num1

        <<"Ingresar el numero 2"

        >> num2

        <<"Ingresar el numero 3"

        >> num3

      //Salida

        Si((num1, num2, num3) alguno es multiplo)entonces

          <<"El numero multiplo es", num

        Sino
 
          <<"Ninguno es multiplo"

        Fin_si

  Fin


