
Una función es un conjunto encapsulado de sentencias que se agrupan bajo un nombre determinado.
Una función permite usar una misma sección de código repetidas veces sólo invocando
su nombre. Sin embargo, las funciones tienen un propósito aún más importante. En el desarrollo
de un gran proyecto de software las funciones permiten a los programadores dividir el código
en pequeñas unidades para poder trabajar independientemente. Crear una nueva función brinda
una oportunidad de dar un nombre a un grupo de sentencias. Las funciones pueden simplicar
un programa al esconder un cómputo complejo detrás de un comando simple, y usando una frase
en castellano en lugar de código complicado. Crear una nueva función puede hacer un programa
más corto al eliminar código repetitivo.
Podemos inventar (casi) cualquier nombre que queramos para nuestra función, al igual que lo
hacemos con las variables. La lista de parámetros especica que información hay que proveer, si
es que la hay, para poder usar (o llamar) la nueva función.
Las escribimos de esta forma:
´´´python
def imprimirDosVeces ( unaCadena ) :
print ( unaCadena )
print ( unaCadena )
´´´
Esta función toma un sólo parámetro, llamado unaCadena. Cualquiera sea ese parámetro (y en
este punto no tenemos idea cuál es), es impreso en pantalla dos veces.
Para llamar esta función, tenemos que proveer una cadena. Por ejemplo, podríamos tener un
programa como este:
imprimirDosVeces ( "No me hagas decirlo dos veces!" )