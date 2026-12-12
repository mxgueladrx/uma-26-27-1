# Relativización
Extiende el modelo de mT añadiendo un oráculo (caja negra asociada a un lenguaje $B$) que responde en un paso si $w \in B$:

Sea $M$ una mTD con oráculo $B$, denotada como $M^B$, el lenguaje aceptado por ella se denota $L(M^B)$.

La máquina $M^B$ escribe $w$ en su cinta oracular, activa la consulta y pasa a un estado de afirmación ($w \in B$) o negación ($w \not\in B$), continuando el cómputo desde ahí (puede consultar tantas veces como quiera).

**Cota temporal** $t(n)$: en una mTD, $M^B$ da como máximo $t(n)$ pasos para entradas de longitud $n$; en una mTnD, cada rama de cómputo debe dar como máximo $t(n)$ pasos.

## Turing reducibilidad
Un lenguaje $A$ es Turing-reducible a $B$ ($A \le_T^p B$) si existe una mTD $M^B$ en tiempo polinómico con oráculo $B$ que decide $A$ ($L(M^B) = A$).

Casos en los que se da $\le_T^p$: 
- **Optimización $\le_T^p$ Decisión**: mediante búsqueda binaria llamando varias veces al problema de decisión para hallar el óptimo (en Karp $\le_m^p$ se cumple Decisión $\le_m^p$ Optimización).
- **Saltos dentro de la jerarquía polinómica**: por ejemplo, MIN-DNF $\le_T^p$ SAT. MIN-DNF (devolver la fórmula normal disyuntiva mínima equivalente) equivale a un cuantificador doble ($\exists \forall$). Delega el $\forall$ al oráculo preguntando si existe algún fallo y negando la respuesta.

Casos en los que no se da $\le_T^p$:
- **Problemas indecidibles**: HALTING $\not\le_T^p$ SAT. Un oráculo decidible no rompe la indecidibilidad en tiempo polinómico.
- **Problemas que exceden el tiempo polinómico**: $EXP \not\le_T^p NL/P/NP$ porque simular ramas de longitud exponencial excede el tiempo polinómico.

Propiedades:
- $A \le_m^p B \implies A \le_T^p B$: calcula $f(w)$ y consulta al oráculo de $B$ para devolver si/no.
- $A \le_T^p A$: consulta al oráculo de A y devolver su respuesta.
- $A\le_T^p B \land B \le_T^p C \implies A \le_T^p C$: se sustituye cada consulta a $B$ por la subrutina polinómica con oráculo de $C$.
- $A\le_T^p B \land B \in P \implies A \in P$: cada consulta se sustituye por el algoritmo polinómico de $B$.
- $A \in P \implies \forall B,\ A \le_T^p B$: la mT ejecuta el algoritmo polinómico de $A$ sin hacer consultas a $B$.
- $A \le_T^p B \land B \in NP \cap co\text{-}NP \implies A \in NP \cap co\text{-}NP$: una mTnD puede adivinar las respuestas del oráculo junto con sus certificados (de $NP$ si adivina SÍ, de $co\text{-}NP$ si adivina NO), verificarlos en tiempo polinómico y aceptar o rechazar.
- $\forall A,\ \overline{A} \le_T^p A$: consulta $w$ al oráculo de $A$ y negar su respuesta.
- **Preservación de NP**: $\le_T^p$ preserva la pertenencia a $NP$ si y solo si $NP = co\text{-}NP$.
	- ($\Rightarrow$) Si preserva $NP$, como $\forall B \in NP,\ \overline{B} \le_T^p B$, se tiene $\overline{B} \in NP$, luego $NP = co\text{-}NP$.
	- ($\Leftarrow$) Si $NP = co\text{-}NP$, entonces $B \in NP \cap co\text{-}NP$, por lo que si $A \le_T^p B$, entonces $A \in NP$.

**Grados bajo** $\le_T^p$: la relación de equivalencia inducida es $A \equiv_T^p B \iff A \le_T^p B \land B \le_T^p A$, y sus clases de equivalencia son los T-grados. Todos los conjuntos $\le_T^p$-completos para $NP$ son $\le_T^p$-equivalentes entre sí.

**Separación entre** $\le_T^p$ **y** $\le_p$: como $\le_p$ es más restrictiva y genera grados más finos. Para todo $A \notin P$ decidible existe un $B$ decidible tal que $A \le_T^p B$ y $A \not\le_m^p B$.

**Complejidad intermedia en $NP$**: el Teorema de Ladner para $\le_m^p$ y de Schöning para $\le_T^p$ demuestra que si $P \neq NP$, existen problemas en NP estrictamente intermedios entre $P$ y los $NP\text{-}completos$.

## Jerarquía polinómica
Torre infinita de clases de complejidad entre $P$ y $PSPACE$ útil para clasificar problemas combinatorios y de lógica/juegos.

En $NP$ aparece un cuantificador existe ($\exists$) y en $co\text{-}NP$ para todo ($\forall$). Al usar oráculos aparecen alternancias ($\exists\forall, \forall\exists, \exists\forall\exists, \dots$). Sea $k$ el número de bloques/alternancias de cuantificadores:
- Clases que empiezan por $\exists$, $\Sigma_k^p$.
- Clases que empiezan por $\forall$, $\Pi_k^p$.
- $NP = \Sigma_1^p$ y $co\text{-}NP = \Pi_1^p$.

**Turing-reducibilidad no determinista** ($A \le_T^{NP} B$): $A$ es Turing-reducible a $B$ ($A \le_T^p B$) si existe una mTnD $M^B$ en tiempo polinómico con oráculo $B$ que decide $A$ ($L(M^B) = A$).

**Clases relativizadas**:
- $P^B=\{A \mid A \le_T^p B\}$
- $NP^B = \{A \mid A \le_T^{NP} B\}$
- Para una clase $C$:
	- $P^C = \bigcup_{B\in C} P^B$
	- $NP^C=\bigcup_{B\in C} NP^B$

![[Pasted image 20261211114336.png]]

**Teorema (caracterización por cuantificadores)**: Para $k \ge 1$, $L\in \Sigma_k^p$ si y solo si existen un polinomio $p$ y una relación $R\in P$: $$x \in L \iff \exists y_1 \forall y_2 \dots Q_ky_kR(x,y_1,\dots,y_k)$$
con $|y_i| \le p(|x|)$ y cuantificadores alternados. El caso dual $\Pi_k^p$ empieza con $\forall y_1 \, \exists y_2 \dots$. Sin cota constante de cuantificadores aparece $TQBF \in PSPACE\text{-}completo$.

- **Propiedad de escalonamiento**: para todo $k \ge 0$, $\Sigma_k^p \cup \Pi_k^p \subseteq \Delta_{k+1}^p \subseteq \Sigma_{k+1}^p \cap \Pi_{k+1}^p$.
- **Definición y ubicación**: $\text{PH} = \bigcup_{k \ge 0} \Sigma_k^p$, cumpliéndose $P \subseteq \text{NP} = \Sigma_1^p \subseteq \Sigma_2^p \subseteq \dots \subseteq \text{PH} \subseteq \text{PSPACE}$. Se conjetura que no colapsa y que $\text{PH} \subsetneq \text{PSPACE}$.
- **Proposición de equivalencia**: para algún nivel $k \ge 1$: 
	1. $\Sigma_k^p = \Sigma_{k+1}^p$
	2. $\Pi_k^p = \Pi_{k+1}^p$
	3. $\Sigma_k^p = \Pi_k^p$
	4. $\Sigma_k^p = \Pi_{k+1}^p$
	5. $\Pi_k^p = \Sigma_{k+1}^p$
- **Teorema del colapso**: para algún nivel $k \ge 1$, la jerarquía colapsa en el nivel $k$: $\Sigma_m^p = \Pi_m^p = \Sigma_k^p$ para todo $m \ge k$.

P vs NP con oráculos:
- **Teorema de Baker, Gill y Solovay**:
    - Existe un oráculo $A$ tal que $P^A \neq \text{NP}^A$ (un lenguaje específico donde las mTnD tienen una ventaja inalcanzable para las mTD).
    - **Colapso**: existe un oráculo $B$ tal que $P^B = \text{NP}^B$ (un oráculo tan potente que aplana la diferencia entre determinismo y no determinismo).
    - **Conclusión:** P vs NP no puede resolverse con técnicas relativizantes (las que siguen valiendo al añadir un oráculo), porque probar $P = NP$ chocaría con $A$ y probar $P \not= NP$ chocaría con $B$.
- **Oráculos aleatorios (Bennett y Gill)**: si cada cadena entra al oráculo $R$ con probabilidad de decidir si pertenece o no de 1/2, se cumple $\Pr[P^R \neq \text{NP}^R] = 1$. Aunque sugiere $P \not= NP$, no lo demuestra porque el caso real es sin oráculo, confirmando que hacen falta técnicas que no relativicen.