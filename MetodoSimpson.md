# Método de Simpson 1/3

El método de Simpson 1/3 es una técnica que se usa para aproximar el valor de una integral definida sin resolverla de forma exacta.  
En pocas palabras, toma tres puntos del intervalo y crea una parábola que “se ajusta” a la función. Con esa parábola, se estima el área bajo la curva.

La fórmula que se utiliza es:

\[
\frac{b - a}{6}\,[ f(a) + 4f(m) + f(b) ]
\]

donde:
- **a** es el límite inferior,
- **b** es el límite superior,
- **m = (a + b) / 2** es el punto medio.

Este método no da un valor exacto, sino una aproximación. Por eso más adelante se calcula también el **error**, comparando lo que da Simpson con un valor considerado “real” o esperado.

En este proyecto, el método se implementa directamente en Scala dentro de una función que recibe otra función como parámetro.
