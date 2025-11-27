# Higher Order Functions en Scala

Las Higher Order Functions (funciones de orden superior) son funciones que pueden recibir otras funciones como parámetro o devolver una función como resultado.  
Este tipo de programación permite escribir código más flexible y reutilizable.

En este trabajo se utiliza una función así para poder integrar distintas expresiones matemáticas sin tener que escribir una función diferente para cada una.

La función principal usada es:

```scala
def integracion(f: Double => Double, a: Double, b: Double): Double
