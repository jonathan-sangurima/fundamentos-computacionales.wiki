
## Nombres:
_*Jonathan Sangurima*_

# EJERCICIOS LIBRO FELIPE-RAMIREZ

## Ejercicio 05.01
Resuelva las expresiones, una por una, en orden de preferencia. Subraye en cada linea la expresión que ha de resolver. 

*  **48 + ## 25 * 10 / 4 + 5**
48 + 25 * **10 / 4** +5

48 + **25 * 2.5** +5

**48 + 62.5** + 5

**110.5 + 5**

_115.5_

*  **50 / 5 > 30 v 2  = 2**

**50 / 5** > 30 v 2 = 2

**10 > 30** v 2 = 2

False v **2 = 2**

**False v True**

_True_

* **(20 + 30)/(10 * **(4/2)**)**

(20 + 30)/(**10 * 2**)

**(20 + 30)**/ 20

**50 / 20**

_2.5_



     
## Ejercicio 05.02
Represente, utilizando los operadores y los símbolos de lógica simbólica, las expresiones que se proponen.


**1. onto o ra es igual a PrecioPro cto multiplicado por el Precio nitrario, menos el onto esc que se haya autorizado.**

Obra <-(PrecioProcto * PrecioNitario) -onoescento


**2. Atori aci n re ito sólo es posible si onto o ra es menor que r ito es onible.**

Atoriancinreito = if( ontoora < ritoinsonible)

**3. ec a o re ito es lo contrario a A tori aci n r ito.**

Ecaroreito -(Atoriancinrito)


# EJERCICIOS LIBRO FARRELL

**1. Explique por que cada uno de los siguientes puede ser o no un nombre de variable adecuado para usted.**

a) **d**   
  
Si porque de es una variable.

b) **dsctamt**

Si puede ser una variable por que respresenta algo.

c) **discountAmount**

Si puede ser un nombre de variable por que representa
a un descuento.

d) **discount Amount**

No puede ser nombre de variable por que no debe haber espacios en el nombre.

e) **discount**

Si puede ser un nombre de variable por que representa
a un importe.

f) **discountAmountForEachNewCustomer**

Si puede ser un nombre de variable por que representa
la programación lógica y diseño.

g) **discountYear2013**

Si puede ser un nombre de variable por que representa
a un importe del año 2013.

h) **2013Discountyear**

No puede ser nombre de variable por que el nombre debe ser separado por mayúsculas.




**2.Si productCost y productPrice son variables numericas  y productName es una variable de cadena, ¿cuales de las siguientes declaraciones son asignaciones validas? Si una declaracion no lo es, explique por que no.**

a) **productCost = 100**

Si es valida.

b) **productPrice = productcost**

Si es valida.

c) **productPrice = productName**

No puede ser variable por que no representa nada el producto.

d) **productPrice = "24.50"**

No porque entre comillas solo van variables de tipo cadena.

e) **15.67 = productCost**

No porque la variable tiene que estar antes que la cantidad.

f) **productCost = 1,345.52**

Si es valida.

g) **productCost = productPrice -10**

Si por que ambas son de tipo cadena

h) **productName = "tapete para ratón"**

Si es valida.

i) **productCost + 20 = productPrice**

Si es valida.

j) **productName = 3 inch nails**

No es valida porque la variable cadena no puede llevar numeros.

k) **productName = 43**

No es valida porque la variable nombre no representa valor.

l) **productName = "44"**

No es valida porque la variable nombre no representa valor.

m) **"99" = productName**

No porque un numero no es variable de tipo cadena.

n) **productName = brush**

Si es valida.

o) **battery = productName**

Si es valida.

p) **productPrice = productPrice**

Si es valida.

q) **productName = productCost**

Si es valida



**3. Suponga que income = 8 y expense = 6.¿Cual es el valor de cada una de las siguientes expresiones?**

a) **income + expense * 2**

28

b) **income + 4 - expense / 2**

3

c) **(income + expense) * 2 **

28

d) **income - 3 * 2 + expense**

16

e) **4 * ((income - expense) + 2) + 10**

26






## **1.	Se requiere crear una cuenta de correo electrónico**.

INICIO
1.	Ingresar el nombre del usuario 1
2.	Ingresar el nombre del usuario 2
3.	Ingresar el apellido del usuario 1
4.	Ingresar el apellido del usuario 2
5.	Ingresar fecha de nacimiento
6.	Ingresar edad
7.	Ingresar usuario para el correo
8.	Ingresar clave para el correo
9.	Presentar correo creado

FIN

NOMBRE
VARIABLE	       DESCRIPCION	       TIPO DE DATO	DOMINIO

Nombre1	            Nombre del usuario 1	Entrada	         X(20)

Nombre2	            Nombre del usuario 2	Entrada	         X(20)

Apellido1         Apellido del usuario 1	Entrada	         X(20)

Apellido2         Apellido del usuario 2	Entrada	         X(20)

Anio_nac     Fecha de nacimiento del usuario	Entrada	         i[1-n]

Edad	             Edad del usuario	        Entrada	         i[0-120]

Usuario 	Usuario desead para el correo	Entrada	         X(20)

Clave	       Clave deseada para el correo	Entrada	         X(4)[4(0-9)]



**Algoritmo orientado a datos**



1.	Ingresar, nombre1 x(20)

2.	Ingresar, nombre2 x(20)

3.	Ingresar, apellido1 x(20)

4.	Ingresar, apellido2 x(20)

5.	Ingresar, anio_nac i[1-n] 

6.	Ingresar, edad i[120]

7.	Ingresar, usuario x(20)

8.	Ingresar, clave x(4)[4(0-9)]




**Mini especificaciones**

INICIO

//Declaración de variables


    nombre 1, nombre 2 x(20)

    apellido 1, apellido 2 x(20)

    anio_nac i[1-n]

    edad i[0-120]

    usuario x(20)

    clave x(4)[4(0-9)]


//Inicialización de variables


    edad <-- 0


    anio_nac <--0


//Entrada de datos

    <<”Ingresar nombre personal 1”

    >>nombre1

    <<”Ingresar nombre personal 2”

    >>nombre2

    <<”Ingresar apellido personal 1”

    >>apellido1

    <<”Ingresar apellido personal 2”

    >>apellido2

    <<”Ingresar año de nacimiento”

    >>anio_nac

    <<”Ingresar edad”

    >>edad

    <<”Ingresar usuario”

    >>usuario

    <<”Ingresar clave”

    >>clave


//Proceso

    <<”El correo creado:”

        + usuario, + clave,

         “es :”, + correo

FIN


## **2.	Se requiere resolver una regla de tres simple.**

### º Ayer 2 camiones transportaron una mercadería desde el puerto hasta el almacén. Hoy 3 camiones, iguales a los de ayer tendrán que hacer 6 viajes para transportar la misma cantidad de mercadería del almacén al centro comercial. ¿Cuántos viajes tuvieron que hacer ayer los camiones?

          Camiones          Viajes necesarios
             3                       6
             2                       x
