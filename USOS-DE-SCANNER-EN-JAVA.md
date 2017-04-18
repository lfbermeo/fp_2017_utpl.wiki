                                                 Usos de scanner en Java

Java tiene un procedimiento  llamado System.in, la cual obtiene la información de usuario. Sin embargo, Sytem.in no es tan simple como System.out. La razón porque no es tan fácil es porque System.in solo lee la información en bytes. Bytes no  sirve de mucho ya que los programas usualmente trabajan con valores de otro tipo (integrales, Strings, bool, etc). Para solucionar este problema usamos la clase Scanner. La clase Scanner está diseñado para leer los bytes y convertirlo en valores primitivos (int, double, bool, etc) o en valores String.

A continuación se detalla el funcionamiento de esta clase:
Primero tiene que crear un objeto Scanner y conectarlo con System.in
Scanner teclado = new Scanner(System.in);

Veamos este código por partes. La primera parte:

-	Scanner teclado
Este código declara una variable llamado teclado. El tipo de data de esta variable es Scanner. Ya que Scanner es una clase, la variable teclado es un objeto de la clase Scanner.
La segunda parte:
-	= new Scanner(System.in);
Tenemos a la vista  el símbolo =, lo cual esta asignando un valor a la variable teclado. El valor es Scanner(System.in) que en palabras comunes está diciendo que el valor de teclado es lo que System.in tenga. Es decir, cuando un usuario presiona una tecla, la computadora convierte esta información en bytes. Estos bytes son guardados en el objeto System.in, y por ultimo son asignados a la variable teclado. Después del símbolo = vemos la palabra clave new lo cual crea un nuevo objeto en la memoria, el tipo de objeto que creara es Scanner(System.in), básicamente está reservando memoria en la computadora para que se pueda guardar la información de System.in.


Referencias Bibliográficas
emonteblack. (2010, September 2). Clase scanner en Java. Retrieved from https://principiosjava.wordpress.com/2010/09/02/clase-scanner-en-java/
Empezando con Java: Clase Scanner en Java. (n.d.). Retrieved April 15, 2017, from http://empezandoconjava.blogspot.com/2012/01/clase-scanner-en-java.html

