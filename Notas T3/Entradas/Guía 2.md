## 2.8 Hay $N$ libros y $M$ cajas. Cada caja puede contener hasta $N$ libros. Cuántas maneras hay de distribuir los libros en las cajas si: 

## a) Los libros son indistinguibles y las cajas distinguibles. 

Podemos usar $M-1$ separadores indistinguibles en vez de $N$ cajas e identificar a las cajas por el orden.  Necesitamos dividir por las posibles permutaciones de los separadores y los libros. Entonces:
$$\# = \frac{(N+M-1)!}{N!(M-1)!}$$

## b) Los libros y las cajas son distinguibles. 

Si los libros y las cajas son distinguibles entonces a cada libro le podemos asignar una (única) caja. Para cada libro tenemos $M$ posibles cajas, entonces:
$$
\# = M^N
$$

## c) Los libros y las cajas son indistinguibles. 

Si los libros y las cajas son indistinguibles, podemos distinguir los estados a partir de la distribución de libros. Es decir, cada estado tiene los libros organizados según un código: 
$$n_{1},n_{2},n_{3},n_{4}...=5,4,2,1,0,0...$$
Donde la restricción es que la suma $\sum\limits n_{i}$  sea igual al número total de libros. Es decir, lo que queremos averiguar es cuantas formas hay de sumar $N$ con hasta $M$ números. La respuesta es la función de partición restringida por número de partes, [que tiene la relación de recurrencia](https://en.wikipedia.org/wiki/Triangle_of_partition_numbers): 
$$
p_{k(n)}= p_{k}(n-k)+ p_{k-1} (n-1)
$$
En realidad, esto está mal. $k$ es exactamente el número de partes, así que no es $p_k(n)$ la respuesta. Creo que es:
$$
\# = \sum\limits_{i=1}^{M}p_i(N)
$$
## d) Los libros son distinguibles y las cajas indistinguibles y no puede haber cajas vacías. 

Números de Stirling de segundo tipo.
$$
\# = \frac{1}{M!} \sum\limits_{k=0}^{M} (-1)^k {M\choose k}k^N
$$
## e) Los libros son distinguibles y las cajas indistinguibles y sí puede haber cajas vacías.

Uso de números de Stirling. No se puede usar $M^N/M!$ porque creo que divide demás (se pueden permutar cajas vacías, pero estas permutaciones no están contadas en $M^N$.

## 2.14

![](Pasted%20image%2020250419200419.png)