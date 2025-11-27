# Cálculo del error

Como el método de Simpson 1/3 es una técnica de aproximación, los resultados que produce no siempre coinciden con el valor real o esperado de una integral.  
Por eso, en este trabajo también se calcula el **error**, que simplemente mide qué tan lejos está el valor obtenido del valor “correcto”.

La fórmula usada para el error es:

\[
error = |\, valorEsperado - valorAproximado \,|
\]

En otras palabras, se toma la diferencia entre los dos valores y se usa su valor absoluto para evitar resultados negativos.

En el proyecto, el cálculo del error se implementa con esta función:

```scala
def error(valorReal: Double, valorAprox: Double): Double =
  math.abs(valorReal - valorAprox)
