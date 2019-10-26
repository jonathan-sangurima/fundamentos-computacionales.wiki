# Sistemas de Numeración

## Nombres:
_*Jonathan Sangurima*_

### Transformación de sistema binario a sistema decimal

<img src="https://raw.githubusercontent.com/jonathan-sangurima/fundamentos-computacionales/master/ima1.jpg" width="500">


1. Escribe el número binario y lista las potencias de 2 de derecha a izquierda. Vamos a convertir el número binario 100110112 a decimal. Primero, escribe el número binario. Luego, escribe las potencias de dos de derecha a izquierda. Empieza en 20, dándole un valor de "1". Incrementa el exponente en uno en cada potencia. Détente cuando la cantidad de elementos de la lista sea igual a la cantidad de dígitos del número binario. En nuestro ejemplo 10011011 tiene ocho dígitos, por lo que la lista con los ocho elementos se verá de la siguiente forma: 128, 64, 32, 16, 8, 4, 2, 1. 

<img src="https://raw.githubusercontent.com/jonathan-sangurima/fundamentos-computacionales/master/ima2.jpg" width="500">


2. Escribe los dígitos del número binario debajo de sus potencias correspondientes. Ahora, escribe 10011011 debajo de los números 128, 64, 32, 16, 8, 4, 2 y 1, para que cada dígito binario corresponda con su potencia de dos. El "1" a la derecha del número binario debe corresponder con el "1" a la derecha de las potencias de dos y así sucesivamente. Si lo prefieres de otra forma, también puedes escribir los dígitos binarios encima de las potencias de dos. Lo que importa es que los números estén en su lugar respectivo.

<img src="https://raw.githubusercontent.com/jonathan-sangurima/fundamentos-computacionales/master/ima3.jpg" width="500">


3. Conecta los dígitos del número binario con sus potencias correspondientes. Dibuja líneas (empezando desde la derecha) que conecten cada dígito del número binario con las potencias de dos que se encuentran listadas en la parte superior. Empieza dibujando una línea desde el primer dígito del número binario hasta la primera potencia de dos en la lista superior. Luego, dibuja una línea desde el segundo dígito del número binario hasta la segunda potencia de dos. Continúa conectando cada dígito con su correspondiente potencia de dos. Esto te ayudará para ver más fácilmente la relación entre los dos conjuntos de números. 

<img src="https://raw.githubusercontent.com/jonathan-sangurima/fundamentos-computacionales/master/ima4.jpg" width="500">


4. Escribe el valor final de cada potencia de dos. Muévete a través de cada dígito del número binario. Si el dígito es 1, escribe su potencia correspondiente de dos por debajo de la línea, abajo del dígito. Si el dígito es 0, escribe un 0 debajo de la línea, abajo del dígito. 
•Ya que "1" corresponde con "1", se convierte en "1", ya que "2" corresponde con "1", se convierte en "2". Ya que "4" corresponde con "0", se convierte en "0". Ya que "8" corresponde con "1", se convierte en "8" y ya que "16" corresponde con "1" se convierte en "16". "32" corresponde con "0" y se convierte en "0", "64" corresponde con "0" por lo tanto se convierte en "0", por último "128" corresponde con "1" y se convierte en "128"

<img src="https://raw.githubusercontent.com/jonathan-sangurima/fundamentos-computacionales/master/ima5.jpg" width="500">


5. Suma los valores finales. Ahora, suma los números escritos debajo de la línea. Esto es lo que debes hacer: 128 + 0 + 0 + 16 + 8 + 0 + 2 + 1 = 155. Ese es el equivalente decimal del número binario 10011011. 

<img src="https://raw.githubusercontent.com/jonathan-sangurima/fundamentos-computacionales/master/ima6.jpg" width="500">


6. Escribe la respuesta junto con el subíndice base. Ahora, todo lo que tienes que hacer es escribir 15510, para mostrar que vas a trabajar con un número decimal, el cual debe operar en potencia de 10. Mientras más practiques la conversión de binario a decimal, más fácil te será memorizar las potencias de dos y podrás realizar la conversión más rápido. 

<img src="https://raw.githubusercontent.com/jonathan-sangurima/fundamentos-computacionales/master/ima7.jpg" width="500">


7. Utiliza este método para convertir un número binario con coma decimal a su forma decimal. Puedes utilizar este método incluso cuando quieres convertir un número binario como 1,12 a decimal. Todo lo que tienes que hacer es saber que el número a la izquierda de la coma decimal está en la posición de unidades (como es normal), mientras que el número a la derecha de la coma decimal está en posición "dividida", o 1 x (1/2). 
•El "1" a la izquierda de la coma decimal es igual a 20, o 1. El 1 a la derecha de la coma decimal es igual a 2-1, o 0,5. Sumando 1 y 0,5 obtienes 1,5, el cual es 1,12 en notación decimal.

EJERCICIOS:
Ejemplo-1.
Convertir de binario a decimal el siguiente valor 1010 .
Solucíón-1.Un numero binario de 4 posiciones tiene valores fijos. Por ejemplo 8421 para cada una de las posiciones 3210. Entonces lo más fácil para numeros de 4 bits, es acordarse de esta codificación. Así el numero 1010 es en realidad la suma de 1×8+1×2 = 10.
          1×8 + 0x4 + 1×2 + 0x1 = 10

Ejemplo-2.
Convertir de binario a decimal el siguiente valor 1101 1001.
Solución-2. El proceso se comienza a complicar cuando tenemos números binarios de una longitud mayor a 8. Esto es debido a que ahora tenemos que verificar la posición de cada uno de los 8 bits. El proceso seria:
   1×2^7 + 1×2^6 + 0x2^5 + 1×2^4 + 1×2^3 +0x2^2 + 0x2^1 + 1×2^0 = 128 + 64 + 0 + 16 + 8 + 0 + 0 + 1 = 217

### Transformación de sistema decimal a sistema binario

Para hacer la conversión de decimal a binario, hay que ir dividiendo el número decimal entre dos y anotar en una columna a la derecha el resto (un 0 si el resultado de la división es par y un 1 si es impar). La lista de ceros y unos leídos de abajo a arriba es el resultado.

EJERCICIOS:
Ejemplo-1.

<img src="https://raw.githubusercontent.com/jonathan-sangurima/fundamentos-computacionales/master/ima8.gif" width="500">


Ejemplo-2.

<img src="https://raw.githubusercontent.com/jonathan-sangurima/fundamentos-computacionales/master/ima9.gif" width="500">


### Operaciones con números binarios

1. Suma de números Binarios 
Las posibles combinaciones al sumar dos bits son  
•	0 + 0 = 0 
•	0 + 1 = 1 
•	1 + 0 = 1 
•	1 + 1 = 10

         100110101
       +  11010101
       ———————————
        1000001010
Operamos como en el sistema decimal: comenzamos a sumar desde la derecha, en nuestro ejemplo, 1 + 1 = 10, entonces escribimos 0 en la fila del resultado y llevamos 1 (este "1" se llama  arrastre). A continuación se suma el acarreo a la siguiente columna: 1 + 0 + 0 = 1, y seguimos hasta terminar todas la columnas (exactamente como en decimal).

2. Resta de números binarios 
El algoritmo de la resta en binario es el mismo que en el sistema decimal. Pero conviene repasar la operación de restar en decimal para comprender la operación binaria, que es más sencilla. Los términos que intervienen en la resta se llaman minuendo, sustraendo y diferencia.
Las restas básicas 0-0, 1-0 y 1-1 son evidentes:
•	0 - 0 = 0 
•	1 - 0 = 1 
•	1 - 1 = 0 
•	0 - 1 = no cabe o se pide prestado al proximo.
La resta 0 - 1 se resuelve, igual que en el sistema decimal, tomando una unidad prestada de la posición siguiente: 10 - 1 = 1 y me llevo 1, lo que equivale a decir en decimal, 2 - 1 = 1. Esa unidad prestada debe devolverse, sumándola, a la posición siguiente. Veamos algunos ejemplos:
Restamos 17 - 10 = 7 (2=345)          Restamos 217 - 171 = 46 (3=690)
        10001                           11011001    
       -01010                          -10101011
       ——————                          —————————
        01111                           00101110
A pesar de lo sencillo que es el procedimiento, es fácil confundirse. Tenemos interiorizado el sistema decimal y hemos aprendido a restar mecánicamente, sin detenernos a pensar en el significado del arrastre. Para simplificar las restas y reducir la posibilidad de cometer errores hay varias soluciones:
•Dividir los números largos en grupos. En el siguiente ejemplo, vemos cómo se divide una resta larga en tres restas cortas:
        100110011101             1001     1001     1101
       -010101110010            -0101    -0111    -0010
       —————————————      =     —————    —————    —————
        010000101011             0100     0010     1011
•Utilizando el complemento a dos. La resta de dos números binarios puede obtenerse sumando al minuendo el complemento a dos del sustraendo. Veamos algunos ejemplos. Hagamos la siguiente resta, 91 - 46 = 45, en binario:
        1011011                                             1011011
       -0101110               C2 de 46 = 1010010           +1010010
       ————————                                            ————————
        0101101                                            10101101
En el resultado nos sobra un bit, que se desborda por la izquierda. Pero, como el número resultante no puede ser más largo que el minuendo, el bit sobrante se desprecia.
Un último ejemplo: vamos a restar 219 - 23 = 196, directamente y utilizando el complemento a dos:
        11011011                                            11011011
       -00010111               C2 de 23 = 11101001         +11101001
       —————————                                           —————————
        11000100                                           111000100
Y, despreciando el bit que se desborda por la izquierda, llegamos al resultado correcto: 11000100 en binario, 196 en decimal.

•Utilizando el complemento a 1. La resta de dos números binarios puede obtenerse sumando al minuendo el complemento a uno del sustraendo y a su vez sumarle el bit de overflow (bit que se desborda).
 
3. Producto de números binarios 
El algoritmo del producto en binario es igual que en números decimales; aunque se lleva cabo con más sencillez, ya que el 0 multiplicado por cualquier número da 0, y el 1 es el elemento neutro del producto.
Por ejemplo, multipliquemos 10110 por 1001:
        10110       
         1001                    
    —————————          
        10110               
       00000                
      00000                
     10110                
    —————————           
     11000110
En sistemas electrónicos, donde se suelen utilizar números mayores, no se utiliza este método sino otro llamado algoritmo de Booth.
 
4. División de números binarios 
La división en binario es similar a la decimal, la única diferencia es que a la hora de hacer las restas, dentro de la división, estas deben ser realizadas en binario. Por ejemplo, vamos a dividir 100010010 (274) entre 1101 (13):
 100010010 |1101
            ——————
- 0000      010101
———————
 10001
- 1101
———————
  01000
 - 0000
 ———————
   10000
  - 1101
  ———————
    00111
   - 0000
   ———————
     01110
    - 1101
    ———————
     00001

EJERCICIOS:

Suma:
Ejemplo-1.

<img src="https://raw.githubusercontent.com/jonathan-sangurima/fundamentos-computacionales/master/ima10.png" width="500">


Ejemplo-2.

<img src="https://raw.githubusercontent.com/jonathan-sangurima/fundamentos-computacionales/master/ima11.jpg" width="500">

 
RESTA:
Ejemplo-1.

<img src="https://raw.githubusercontent.com/jonathan-sangurima/fundamentos-computacionales/master/ima12.png" width="500">

 
Ejemplo-2.

<img src="https://raw.githubusercontent.com/jonathan-sangurima/fundamentos-computacionales/master/ima13.gif" width="500">

 
PRODUCTO:
Ejemplo-1.
 
<img src="https://raw.githubusercontent.com/jonathan-sangurima/fundamentos-computacionales/master/ima14.png" width="500">


Ejemplo-2.

<img src="https://raw.githubusercontent.com/jonathan-sangurima/fundamentos-computacionales/master/ima15.jpg" width="500">

 
DIVISION:
Ejemplo-1.

<img src="https://raw.githubusercontent.com/jonathan-sangurima/fundamentos-computacionales/master/ima16.png" width="500">

 
Ejemplo-2.

<img src="https://raw.githubusercontent.com/jonathan-sangurima/fundamentos-computacionales/master/ima17.gif" width="500">







