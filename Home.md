Welcome to the RECURSIVIDAD-FACTORIAL-JAVA-PYTHON wiki!

Escribimos un programa recursivo, para realizar un popular cálculo matemático. Considere el factorial de un entero positivo n, escrito como n! (y se pronuncia como “factorial de n”), que viene siendo el producto 
n · (n – 1) · (n – 2) · … · 1
en donde 1! es igual a 1 y 0! se defi ne como 1. Por ejemplo, 5! es el producto 5 · 4 · 3 · 2 · 1, que es igual a 120.
El factorial del entero numero (en donde numero 􀁶 0) puede calcularse de manera iterativa (sin recursividad), usando una instrucción for de la siguiente manera:
factorial = 1;
for ( int contador = numero; contador >= 1; contador-- )
factorial *= contador;
n! = n · (n – 1)!

 // Fig. 15.3: CalculoFactorial.java
 // Método factorial recursivo.
 
public class CalculoFactorial
 {
 // declaración recursiva del método factorial
 public long factorial( long numero )
 {
 if ( numero <= 1 ) // evalúa el caso base
 return 1; // casos base: 0! = 1 y 1! = 1
 else // paso recursivo
 return numero * factorial( numero - 1 );
 } // fin del método factorial

 // imprime factoriales para los valores del 0 al 10
 public void mostrarFactoriales()
 {
 // calcula los factoriales del 0 al 10
 for ( int contador = 0; contador <= 10; contador++ )
 System.out.printf( "%d! = %d\n", contador, factorial( contador ) );
 } // fin del método mostrarFactoriales
public static void main( String args[] )
{
 CalculoFactorial calculoFactorial = new CalculoFactorial();
 calculoFactorial.mostrarFactoriales();
 }



 } // fin de la clase CalculoFactorial

https://www.dropbox.com/home/Estructura%20de%20Datos?preview=FACTORIAL.png



https://www.dropbox.com/s/kfh5ss6uzx029by/FACP.png?dl=0

https://www.dropbox.com/s/95tl7xzrolkemxx/FAC%20P2.png?dl=0





