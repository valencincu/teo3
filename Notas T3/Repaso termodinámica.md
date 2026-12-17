La termodinámica es una teoría fenomenológica. Describe parámetros termodinámicos: cantidades macroscópicas definidas experimentalmente y asociadas a un sistema macroscópico (P, V, T, $\vec E$, $\vec B$, etc.). Los parámetros termodinámicos pueden ser extensivos o intensivos.
- El estado termodinámico de un sistema está especificado por el conjunto de parámetros termodinámicos relevantes.
- Si el estado termodinámico no cambia en el tiempo, corresponde a un equilibrio termodinámico.
- Una sustancia está caracterizada por su ecuación de estado: una relación funcional entre los parámetros termodinámicos en equilibrio.

## Primer principio de la termodinámica

El calor es la cantidad que un sistema absorbe o entrega cuando su temperatura cambia sin ningún trabajo externo:

$$
Q = c \Delta T\qquad \text{con $c$ la capacidad calorífica}
$$

Experimentalmente, se observa que para el mismo $\Delta T$, $Q$ depende de como se calientael sistema ($\Rightarrow c$ depende de la forma). Definimos:

$$
c_x = \left.\frac{dQ}{dT}\right|_x
$$

El primer principio, es, entonces:

$$
\Delta U = Q - W = Q + W_\text{ext}
$$

Notablemente, $\Delta U$ es una función de estado: no depende del camino recorrido entre dos estados. Además, es extensiva. $U$ es la *energía interna* del sistema. En un proceso reversible:

$$
dU = dQ - P dV
$$

Como $dU$ es un diferencial exacto ($U (T, V)$):

$$
dU = \left.\frac{\partial U}{\partial T}\right|_V dT + \left.\frac{\partial U}{\partial V}\right|_T dV
$$

Entonces,

$$
dQ = \left.\frac{\partial U}{\partial T}\right|_V dT + \left(\left.\frac{\partial U}{\partial V}\right|_T + P \right) dV
$$

Que implica que:

$$
\left.\frac{dQ}{dT}\right|_V = \frac{dU}{dT} = c_v
$$

Si controlamos $P$ y $T$, $U(P, T)$:

$$ \begin{aligned}
dU = \left.\frac{\partial U}{\partial T}\right|_P dT + \left.\frac{\partial U}{\partial P}\right|_T dP \\
dV = \left.\frac{\partial V}{\partial T}\right|_P dT + \left.\frac{\partial V}{\partial P}\right|_T dP
\end{aligned}$$

que implica que:

$$
dQ = \left.\frac{\partial U}{\partial T}\right|_P dT + \left.\frac{\partial U}{\partial P}\right|_T dP + P \left( \left.\frac{\partial V}{\partial T}\right|_P dT + \left.\frac{\partial V}{\partial P}\right|_T dP \right) 
$$

Entonces:

$$
\left. \frac{dQ}{dT} \right|_P = \left( \left. \frac{dU}{dT}\right|_P + P \left.\frac{dV}{dT}\right|_P\right) = c_p
$$

> [!NOTE] Para un gas ideal, $U= \frac{3}{2} NkT$, entonces $c_v = 3/2 N_k$ y $c_p = 5/2 Nk$. 

## Segundo principio de la termodinámica

Definimos a una fuente térmica como un sistema lo suficientemente grande tal que cualquier pérdida o ganancia de $Q$ no afecta su temperatura.

De la observación sabemos que hay procesos que cumplen la primera ley, pero que nunca ocurren. La segunda ley incorpora esta observación en dos postulados equivalentes:

**Postulado de Kelvin:** No existe ninguna transformación termodinámica cuyo único efecto sea extraer calor de una fuente y lo convierta enteramente en trabajo.

**Postulado de Clausius:** No existe ninguna transformación termodinámica cuyo único efecto sea extraer calor de un reservorio más frio y se lo entregue a uno más caliente.

Demostración de equivalencia:

Kelvin $\Rightarrow$ Clausius: Suponemos que existe una transformación termodinámica cuyo único efecto sea extraer calor de un reservorio más frio y se lo entregue a uno más caliente. Entonces, se puede poner una máquina térmica entre el reservorio caliente y el frio que produzca trabajo.

Clausius $\Rightarrow$ Kelvin: Suponemos que existe una transformación cuyo único efecto sea extraer calor de una fuente y convertirlo enteramente en trabajo. Se puede usar ese trabajo para alimentar una máquina térmica que extraiga calor de una fuente más fria y realimentarlo a la fuente original.

## Entropía

El diferencial:

$$
\frac{dQ}{T} \qquad \text{es exacto}
$$

En un ciclo de Carnot (dos isotermas, dos adiabáticas): $\Delta U = 0$, y $\Delta (Q/T)$ también, aunque $Q$ y $W$ sean distintos a 0. Teorema de Clausius: En cualquier transformación cíclica:

$$
\oint \frac{dQ}{T} \leq 0
$$

Toda maquina reversible operando entre dos temperaturas dadas tiene la misma eficiencia.

Se define la entropía (función de estado) entre dos puntos de equilibrio como:

$$
S(B) - S(A) = \int_A^B\frac{dQ}{T}
$$
donde la integral se realiza por una transformación reversible. Si tenemos un sistema aislado térmicamente,

$$
S(B) - S(A) \geq \int_A^B \frac{dQ}{dT}
$$

Donde la igualdad se cumple para procesos reversibles. 

**LA ENTROPÍA DE UN SISTEMA TÉRMICAMENTE AISLADO NUNCA DISMINUYE.** Luego, el equilibrio de un sistema aislado es el estado de máxima entropía consistente con los vínculos.

Otra escritura de la segunda ley:

*No existe ningún proceso tal que para algún sistema aislado disminuya su entropía.*

Expansión libre de un gas en contacto con una fuente térmica: como la temperatura es constante, no cambia la energía interna. Para calcular la entropía, se elige una isoterma (transformación reversible) y se integra $dQ / T$. Como en un proceso isotérmico $dU=0$, $dQ=PdV$ y se puede llegar a que:

$$
\Delta S = Nk \ln \left( \frac{V_2}{V_1} \right) 
$$

Como el reservorio no recibe calor $\Delta S_\text{reservorio} = 0$.

Aumenta la entropía. En un proceso isotérmico, el gas podría haber realizado trabajo, pero no lo hizo. La entropía ganada indica el trabajo que se podría haber realizado: S como medida de energía no disponible para hacer trabajo.

