# Intratabilidad
## Introducción
Problemas con solución pero muy costosos que son inútiles en la práctica. Herramientas de demostración formal para probar que lo intratable existe:
- **Teorema de jerarquía en espacio**: disponer de más memoria permite resolver problemas más complejos. Es la base para demostrar que $NL \subsetneq PSPACE$.
- **Teorema de jerarquía en tiempo**: disponer de más tiempo permite resolver problemas más complejos. Es la base para demostrar que $P \subsetneq EXP$.

## Teorema de jerarquía de espacio
Una función $s: \mathbb{N} \to \mathbb{N}$ es espacio construible si una mTD es capaz de recibir una entrada de tamaño $n$ y calcular el valor de $s(n)$ en binario usando máximo espacio $O(s(n))$.

$s(n)$ debe ser al menos $\log n$ (en la mT offline, guardar el puntero de la cabeza lectora en binario requiere $\log_2 n$ celdas en la cinta de trabajo). La máquina se acota calculando la memoria que va a usar (ese cálculo no puede consumir más memoria que el propio espacio acotado).

**Teorema**: para cualquier función espacio construible $g: \mathbb{N} \to \mathbb{N}$, existe un lenguaje $A$ que es decidible en espacio $O(g(n))$, pero no es decidible en espacio $o(g(n))$.

Dadas $f, g: \mathbb{N} \to \mathbb{N}$ donde $f(n) \in o(g(n))$ y $g(n)$ es espacio construible, se cumple que: $SPACE(f(n)) \subsetneq SPACE(g(n))$

Si llamamos $h(n)$ al espacio de decisión de $A$: 
- $h(n) \in O(g(n))$ implica que, si existe $\lim_{n\to\infty} \frac{h(n)}{g(n)}$, no es $\infty$. 
- $h(n) \notin o(g(n))$ implica que, si existe $\lim_{n\to\infty} \frac{h(n)}{g(n)}$, no es 0.

Se define $A$ como el lenguaje aceptado por una mT simuladora $M_S$ diseñada para: 
- Imponer un presupuesto de espacio $O(g(n))$.
- Simular a la máquina codificada en la entrada sobre su propia codificación
- Hacer lo contrario de lo que haga esa máquina cuando logre terminar dentro del límite. La prueba aplica la diagonalización en cuatro pasos:
	1. Construir un universo (lista de posibilidades).
	2. Definir un lenguaje sobre la diagonal aplicando una autorreferencia negativa.
	3. Identificar que el supuesto a rechazar está en el universo y es legal.
	4. Detectar el punto crítico que lleva a contradicción. ($g(n)$ es espacio construible para que $M_S$ pueda calcular y marcar un bloque de $g(n)$ celdas en su cinta sin salirse de $O(g(n))$).

![[Pasted image 20261209173950.png]]

![[Pasted image 20261209174026.png]]

## Teorema de jerarquía de tiempo
Una función $t: \mathbb{N} \to \mathbb{N}$ es tiempo construible si una mTD es capaz de recibir una entrada de tamaño $n$ y calcular el valor de $t(n)$ en binario usando máximo tiempo $O(t(n))$.

$t(n)$ debe ser al menos $n \log n$ (leer la entrada de tamaño $n$, y el factor $\log n$ responde al sobrecoste de gestionar índices y simular cintas en el modelo de mTD). La máquina se acota calculando el tiempo que va a usar (ese cálculo no puede consumir más tiempo que el propio tiempo acotado).

**Teorema**: para cualquier función tiempo construible $g: \mathbb{N} \to \mathbb{N}$, existe un lenguaje $A$ que es decidible en tiempo $O(g(n))$, pero no es decidible en tiempo $o\left(\frac{g(n)}{\log g(n)}\right)$.

Dadas $f, g: \mathbb{N} \to \mathbb{N}$ donde $f(n) \in o\left(\frac{g(n)}{\log g(n)}\right)$ y $g(n)$ es tiempo construible, se cumple que: $TIME(f(n)) \subsetneq TIME(g(n))$

Si llamamos $h(n)$ al tiempo de decisión de $A$: 
- $h(n) \in O(g(n))$ implica que, si existe $\lim_{n\to\infty} \frac{h(n)}{g(n)}$, no es $\infty$. 
- $h(n) \notin o(\frac{g(n)}{\log g(n)})$ implica que, si existe $\lim_{n\to\infty} \frac{h(n)·\log g(n)}{g(n)}$, no es 0.

![[Pasted image 20261209175058.png]]

## Definición de intratabilidad
Un problema (o lenguaje) $L \subseteq \Sigma^*$ es formalmente intratable si: $L \notin P$

**Intratabilidad demostrable**: problemas que cumplen $L \notin P$ de forma demostrada, usando los teoremas de jerarquía ($P \subsetneq EXP$ y $P \subseteq PSPACE \subsetneq EXPSPACE$). Por ejemplo $GENERALIZED\text{-}CHESS \in EXP\text{-}completo$ y $EQ\text{-}ER\uparrow \in EXPSPACE\text{-}completo$.

**Intratabilidad condicional**: problemas sin algoritmo polinómico conocido, pero para los que tampoco se ha demostrado formalmente que no exista.
- **Intratabilidad condicional estándar (asume** $P \neq NP$**)**: aprovecha la computación no determinista. Por ejemplo $SAT \in NP\text{-}completo$.
- **Intratabilidad condicional fuerte (asume** $P \neq \text{PSPACE}$**)**: aprovecha el espacio polinómico reutilizando la memoria un número ilimitado de veces. Por ejemplo $GENERALIZED\text{-}GEOGRAPHY \in PSPACE\text{-}completo$.

**Intratabilidad por tamaño de salida**: problemas cuya salida tiene tamaño superpolinómico o exponencial, por lo que ningún algoritmo puede escribirla completa en tiempo polinómico. Por ejemplo generar las permutaciones de $n$ elementos.