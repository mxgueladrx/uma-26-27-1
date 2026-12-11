# Relativización
Extiende el modelo de mT dotándola de un oráculo (dispone de información casi gratis).

El oráculo está asociado a un lenguaje dado $B$. La máquina dispone de una cinta oracular donde escribe una cadena $w$. Al activar la consulta, el oráculo indica en un único paso de cálculo si $w \in B$ ($q_{acc}$) o $w \notin B$ ($q_{rej}$). La llamada cuesta un solo paso de cómputo y puede consultarse tantas veces como se desee.

Sea $M$ una mTD con oráculo $B$, denotada como $M^B$, el lenguaje aceptado por ella se denota $L(M^B)$.

Sea $t$ una función de complejidad temporal:
- $M^B$ está acotada temporalmente por $t(n)$ si, para toda entrada de longitud $n$, $M^B$ da como máximo $t(n)$ pasos antes de detenerse.
- Si $M$ es una mTnD, esta cota se exige en el peor caso sobre todas sus elecciones: cada rama de cómputo de $M^B$ sobre entradas de longitud $n$ debe dar, a lo sumo, $t(n)$ pasos.

## Turing reducibilidad
Un lenguaje $A$ es Turing-reducible a $B$ en tiempo polinómico determinista ($A \le_T^p B$) si existe una mTD, $M^B$, acotada en tiempo polinómico y con oráculo $B$, tal que decide el lenguaje $A$ ($L(M^B) = A$).

Casos en los que se da $\le_T^P$: 
- Problemas de decisión y optimización: los problemas de optimización devuelven un valor óptimo y son NP-difíciles. Mediante búsqueda binaria, una mTD puede llamar múltiples veces al problema de decisión correspondiente (que es NP-completo) para hallar el óptimo, cumpliéndose Optimización $\le_T^p$ Decisión. (Bajo Karp $\le_m^p$, en cambio, no se cumple en ese sentido, pero sí Decisión $\le_m^p$ Optimización}).
- **Saltos dentro de la jerarquía polinómica**: por ejemplo, MIN-DNF $\le_T^p$ SAT. MIN-DNF (devolver la fórmula normal disyuntiva mínima equivalente) equivale a un cuantificador doble ($\exists \forall$: existe una fórmula más pequeña que para todas las asignaciones es equivalente) y está en NP-difícil pero no en NP. La máquina delega la parte pesada del $\forall$ al oráculo de SAT negando la pregunta (¿existe algún fallo?) e invirtiendo la respuesta.

Casos en los que no se da $\le_T^P$:
- **Problemas indecidibles**: no se cumple HALTING $\le_T^p$ SAT. Si $A$ es indecidible y el oráculo $B$ es decidible, tener las respuestas de $B$ no rompe la indecibilidad, pues simular ejecuciones infinitas no es tiempo polinómico.
- **Problemas que exceden el tiempo polinómico**: si $A$ está en EXP y el oráculo $B$ está en NL, P o NP, no es posible reducir $A$ a $B$ en tiempo polinómico porque la consulta más larga tiene tamaño $O(n^k)$ y simular ramas de longitud exponencial excede el tiempo polinómico.

Propiedades:
- $A \le_m^p B \implies A \le_T^p B$: calcula $f(w)$ y consulta al oráculo de $B$ para devolver si/no.
- $A \le_m^p A$: consulta al oráculo de A y devolver su respuesta.
- $A\le_m^p B \land B \le_m^p C \implies A \le_m^p C$: se sustituye cada consulta a $B$ por la subrutina polinómica con oráculo de $C$.
- $A\le_m^p B \land B \in P \implies A \in P$: cada consulta se sustituye por el algoritmo polinómico de $B$.
- $A \in P \implies \forall B,\ A \le_T^p B$: la mT ejecuta el algoritmo polinómico de $A$ sin hacer consultas a $B$.
- $A \le_m^p B \land B \in NP \cap co\text{-}NP \implies A \in NP \cap co\text{-}NP$: una mTnD puede adivinar las respuestas del oráculo junto con sus certificados (de NP si adivina SÍ, de co-NP si adivina NO), verificarlos en tiempo polinómico y aceptar o rechazar.
- $\forall A,\ \overline{A} \le_T^p A$: consulta $w$ al oráculo de $A$ y negar su respuesta.
- **Preservación de NP**: $\le_T^p$ preserva la pertenencia a NP si y solo si NP = co-NP.
	- ($\Rightarrow$) Si preserva NP, dado cualquier $B \in NP$, como $\overline{B} \le_T^p B$, se deduce $\overline{B} \in NP$, luego $B \in co\text{-}NP$ y NP = co-NP.
	- ($\Leftarrow$) Si NP = co-NP, cualquier $B \in NP$ cumple $B \in NP \cap co\text{-}NP$, por lo que si $A \le_T^p B$, entonces $A \in NP$.

**Grados bajo** $\le_T^p$: la relación de equivalencia inducida es $A \equiv_T^p B \iff A \le_T^p B \land B \le_T^p A$, y sus clases de equivalencia son los T-grados. Todos los conjuntos $\le_T^p$-completos para NP son $\le_T^p$-equivalentes entre sí.

**Separación entre** $\le_T^p$ **y** $\le_p$: como $\le^p$ es más restrictiva que $\le_T^p$, agrupa menos problemas y genera grados más finos (clases de equivalencia más pequeñas). Para todo $A \notin P$ decidible existe un $B$ decidible tal que $A \le_T^p B$ y $A \not\le_m^p B$.

**Complejidad intermedia en NP**: tres casos lógicos: 
- $P = NP$ (un solo grado). 
- $P \neq NP$ con solo dos grados ($P$ y los completos).
- $P \neq NP$ con más de dos grados. 
El Teorema de Ladner para $\le_m^p$ y de Schöning para $\le_T^p$ demuestra que el caso 2 es imposible: si $P \neq NP$, existen problemas en NP estrictamente intermedios entre $P$ y los NP-completos.

## Jerarquía polinómica
Define una torre infinita de clases de complejidad entre **P** y **PSPACE** útil para clasificar problemas combinatorios y de lógica/juegos.

En NP aparece un cuantificador existe ($\exists$) y en co-NP para todo ($\forall$). Al usar oráculos aparecen alternancias ($\exists\forall, \forall\exists, \exists\forall\exists, \dots$). Sea $k$ el número de bloques/alternancias de cuantificadores:
- Las clases que empiezan por $\exists$ forman la familia $\Sigma_k^p$.
- Las que empiezan por $\forall$ forman la familia $\Pi_k^p$.
- $NP = \Sigma_1^p$ y $co\text{-}NP = \Pi_1^p$.

**Turing-reducibilidad no determinista** ($A \le_T^{NP} B$): $A$ es Turing-reducible a $B$ en tiempo polinómico no determinista si existe una mTnD, $M^B$, acotada en tiempo polinómico con oráculo $B$ tal que $L(M^B) = A$.

- $P^B=\{A \mid A \le_T^p B\}$
- $NP^B = \{A \mid A \le_T^{NP} B\}$
- Para una clase $C$:
	- $P^C = \bigcup_{B\in C} P^B$
	- $NP^C=\bigcup_{B\in C} NP^B$

![[Pasted image 20261211114336.png]]

**Teorema (caracterización por cuantificadores)**: $L\in \Sigma_k^p$ si existe una relación $R$ en P y los cuantificadores se alternan: $$x \in L \iff \exists y_1 \forall y_2 \dots Q_ky_kR(x,y_1,\dots,y_k)$$
El caso dual $\Pi_k^p$ empieza con $\forall y_1 \, \exists y_2 \dots$. Si el número de cuantificadores no está acotado por una constante, aparece TQBF, completo para PSPACE.

- **Propiedad de escalonamiento**: para todo $k \ge 0$, $\Sigma_k^p \cup \Pi_k^p \subseteq \Delta_{k+1}^p \subseteq \Sigma_{k+1}^p \cap \Pi_{k+1}^p$.
- **Definición y ubicación**: $\text{PH} = \bigcup_{k \ge 0} \Sigma_k^p$, cumpliéndose $P \subseteq \text{NP} = \Sigma_1^p \subseteq \Sigma_2^p \subseteq \dots \subseteq \text{PH} \subseteq \text{PSPACE}$. No se sabe si alguna inclusión es estricta o si la jerarquía colapsa, aunque se conjetura que los niveles no colapsan y que $\text{PH} \subsetneq \text{PSPACE}$.
- **Proposición de equivalencia**: para un nivel $k$ dado son equivalentes: (1) $\Sigma_k^p = \Sigma_{k+1}^p$, (2) $\Pi_k^p = \Pi_{k+1}^p$, (3) $\Sigma_k^p = \Pi_k^p$, (4) $\Sigma_k^p = \Pi_{k+1}^p$ y (5) $\Pi_k^p = \Sigma_{k+1}^p$.
- **Teorema del colapso**: si para algún $k \ge 1$ se cumple $\Sigma_k^p = \Pi_k^p$, entonces para todo $m \ge k$ se tiene $\Sigma_m^p = \Pi_m^p = \Sigma_k^p$; es decir, la jerarquía colapsa en el nivel $k$.

P vs NP con oráculos:
- **Teorema de Baker, Gill y Solovay**:
    - Existe un oráculo $A$ tal que $P^A \neq \text{NP}^A$ (un lenguaje específico donde las mTnD tienen una ventaja inalcanzable para las mTD).
    - **Colapso**: existe un oráculo $B$ tal que $P^B = \text{NP}^B$ (un oráculo tan potente que aplana la diferencia entre determinismo y no determinismo).
    - **Conclusión:** Si una prueba relativizante concluyera $P = NP$, contradiría la separación ($P^A \neq \text{NP}^A$); si concluyera $P \neq NP$, contradiría el colapso ($P^B = \text{NP}^B$). Por tanto, P vs NP no puede resolverse mediante técnicas relativizantes.
- **Oráculos aleatorios - Resultado de Bennett y Gill**:
    - Un oráculo aleatorio $R$ se construye antes del cómputo decidiendo de forma independiente si cada cadena $x$ pertenece a $R$ lanzando una moneda.
    - Bennett y Gill demostraron que $\Pr[P^R \neq \text{NP}^R] = 1$.
    - Aunque sugiere que $P \neq NP$, no lo demuestra, porque el caso real corresponde a no tener oráculo y no a un oráculo aleatorio. P vs NP no puede resolverse mediante técnicas que relativicen.