La matemática y la computación

En este capítulo vamos a trabajar con dos mundos que están muy relacionados: el de la matemática y el de la computación, empezando con el primero que nos es mucho más conocido.


Números, fórmulas y resultados

La base de la matemática son los números. Si uno escribe


0

cualquiera puede entender que nos referimos al cero. Lo mismo pasa con 1, 20 ó 45. Pero, ,qué pasa si escribimos 1 + 1? Simple, todos sabemos que uno mas uno es dos. Lo interesante acá es que hemos logrado expresar al dos sin escribir 2 en ninguna parte. Lo hicimos a partir de una fórmula, calculando cuanto daba la suma de 1 más 1. Decimos que el más es un operador, el de la suma, pero hay otros: el operador resta (-), el de multiplicación(*) y el de división(/) son ejemplos clásicos. Veamos otra fórmula:


2 + 3 ∗ 4

Esta vez, tenemos que recordar que la multiplicación tiene prioridad sobre la suma, por lo que se resuelve primero. Es decir, lo anterior es equivalente a


2 + (3 ∗ 4)

∗

lo cual a su vez equivale a 2 + 12, ya que 3 4 es 12. Luego, el resultado final es 14. Una vez más, hemos expresado a un número -el catorce- sin escribirlo explícitamente, sin poner 14 en ningún lado. Y hemos podido llegar a él reduciendo la fórmula original, achicándola de a un paso a la vez.

Además, en matemática contamos con variables, que sirven para denotar números que no se sabe en principio cuánto valen. Por ejemplo, si vamos a comer entre 4 amigos y llega la hora de pagar la cuenta, sabemos que a cada uno le tocará pagar

x/4

donde x es el precio total de la comida, no hace falta saber a priori cuanto será el total para saber la cuenta que hay que hacer, para cualquier comida siempre dividimos el total por 4. Ahora sí, si mañana vamos y gastamos 40, haremos 40/4 y cada uno pagará 10, o si gastamos 80 haremos 80/4 y cada uno pagará 20. Lo útil es que la fórmula aplica para cualquier precio (para todo lo demás tenemos MasterCard).

Ahora, ,qué pasa si tampoco sabemos cuantos comensales seremos? Podemos tomar la ecuación de arriba y cambiar el 4 por una variable:


x/y

donde x sigue siendo el precio total e y es ahora la cantidad de comensales. Si sabemos que seremos cuatro, como en el ejemplo original, nos queda x/4, como era de esperarse.


Expresiones y reducciones

image

Pasamos ahora al aspecto técnico, así que presten mucha atención! Diremos que una e xpresión es una combinación de n úmeros y v ariables mediante o peraciones. Ejemplos de expresiones son:

image

0 2 + 2 x + 1 (x − x) + 1

√x + y − 4 2xy

−b ± √b2 − 4ac

image

image

2a


−

−

Las expresiones suelen poder reducirse a otras e quivalentes pero más sencillas. Cuando no pueden reducirse más decimos que son irreducibles. En el ejemplo anterior, la expresión 0 representa al cero, y no puede reducirse más. 2 + 2 en cambio, se reduce a 4 y ahí ya no puede reducirse más. Decimos entonces que 2 + 2 evalúa a 4. x + 1 en cambio no puede reducirse a un número ya que a priori no sabemos cuanto vale x. (x x) + 1 por otro lado, puede reducirse a 0 + 1, luego 0 + 1 se reduce a 1. Entonces podemos decir que (x x) + 1 evalúa a 1.

Existen expresiones que no evalúan a nada, como por ejemplo 20/0, ya que no se puede dividir por cero. También debemos cuidarnos de las cosas que parecen expresiones pero no lo son, por estar mal escritas, como por ejemplo:


2 + 3 + 2 + ∗ 5 x + 5/


Programas

Un programa no es muy distinto de una serie de expresiones matemáticas escritas una atrás de la otra, con números, variables y operaciones. Al correr el programa, las líneas se han de ejecutar en orden, una a la vez, como si las fuéramos poniendo en una calculadora. Dicho de otra manera, un programa es una lista de operaciones que deben seguirse en orden para poder realizar un cálculo (de manera similar a lo que una receta de cocina es a un postre). Veamos un ejemplo bien simple:

x 5

print(x)

Nos preguntamos ,qué hace este programa al ejecutarse? Lo primero que vemos es que el programa

print(x)

x 5

tiene dos líneas, lo primero que se calculará es la primera línea, y luego la segunda

Una de las diferencias más notorias entre la matemática y un programa es que en el caso de los programas, las variables pueden tener un valor en cierto momento y otro distinto luego, algo que no pasa en matemática.

En este caso, la primera línea se lee así: a la variable x le asignamos el valor 5. Ojo, no significa que x y 5 son lo mismo, ni que son iguales. Lo que significa es que la variable x va a guardar el valor 5 a partir de esa línea hasta que otra línea le cambie el valor. Después, se pasa a ejecutar a la segunda línea print(x), que se lee así: mostrar el valor de x en la pantalla. Como a x se le ha asignado el valor 5, en la pantalla se mostrará un 5. Después de eso no hay más líneas de código así que el programa termina. Nótese que x es tan solo el nombre que tiene la variable dentro del programa, y el usuario eso no lo ve.


Cadenas

Además de los números, nos será útil trabajar con texto. Para eso vamos a utilizar las cadenas. Una cadena es simplemente una tira de símbolos (como los que vemos en el teclado de una computadora y algunos más). Las cadenas se escriben entre comillas, veamos algunos ejemplos:

11 Soy una cadena 11 11 V e i n t i c i n c o 11

112511

Es importante notar que la computadora distingue entre el número 25 (escrito sin comillas) y la cadena "25". Si utilizamos la expresión sin comillas, nos estaremos refiriendo al número, y si utilizamos las comillas, nos estaremos refiriendo a la cadena de longitud 2, compuesta por los símbolos 2 y 5. A la hora de hacer cuentas, podremos hacerlas sólo cuando trabajemos con números, y nunca con cadenas.

Veamos cómo escribir un programa que le pide al usuario una cadena y la muestra por pantalla:


x input("Ingrese su nombre7)


print("El nombre ingresado es7) print(x)

En este caso, la primera línea del programa indica que al ejecutarse,


x input("Ingrese su nombre7)


image

se asignará a la variable x la cadena que ingrese el usuario, y a su vez la cadena "Ingrese su

print(x)

nombre" es el texto que se le mostrará al usuario al momento de ejecución, para que sepa qué dato se le está pidiendo.

Luego tenemos al mismo

print("El nombre ingresado es7)

,


que sirve

que teníamos antes, pero precedido por un para que en la pantalla se lea al terminar "El nom-

bre ingresado es" y luego el valor de la variable x, que fue asignado con la cadena que ingresó el

usuario.

Irnicialmente, vamos a esquematizar a los programas dividiéndolos de la siguiente manera:

    Entrada de datos

    Cálculo y procesamiento

    Salida de resultados

Por ahora, vamos a hacer programas que sirvan para resolver cuentas, como una calculadora. Más tarde, a lo largo de las prácticas, iremos introduciendo de a poco otras aplicaciones de los programas.


Programas en Python

A la hora de escribir programas en una hoja de papel, uno puede tomarse ciertas licencias porque en esos casos no hace falta que el programa sea entendido por una computadora. Pero cuando quiere que así sea, es necesario escribir los programas en un lenguaje de programación real. En nuestro caso, el lenguaje es Python. El lenguaje Python es relativamente sencillo de entender comparado con otros lenguajes de programación como ( o Java, sin embargo, como todo lenguaje de programación, deben respetar estrictamente sus reglas, o de lo contrario la computadora no será capaz de entenderlo.

Notas preliminares


image

Los ejercicios marcados con el símbolo * constituyen un subconjunto mínimo de ejerci- tación. Sin embargo, aconsejamos fuertemente hacer t odos los ejercicios.


