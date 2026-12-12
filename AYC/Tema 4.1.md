# Complejidad espacio - PSPACE
## Introducción
$$ SPACE(s(n))=\{L\mid L \text{ se decide en espacio } O(s(n)) \text{ por una mTD}\} \\ NSPACE(s(n))=\{L\mid L \text{ se decide en espacio } O(s(n)) \text{ por una mTnD}\} $$
- $PSPACE = \bigcup_{k \ge 1} SPACE(n^k)$**:** Espacio polinómico determinista.

## Clase PSPACE
SAT se puede resolver en espacio lineal $O(n)$: una mTD puede probar todas las asignaciones de verdad una a una reutilizando la misma memoria y aceptar si alguna evalúa a TRUE.

**Teorema de Savitch**: para cualquier función $f: \mathbb{N} \to \mathbb{R}^+$: $$NSPACE(f(n)) \subseteq SPACE(f^2(n))$$
Como el cuadrado de un polinomio es otro polinomio, $PSPACE = NPSPACE$.

**Estrategia de alcanzabilidad**: se comprueba si $N$ puede pasar de una configuración $c_1$ a $c_2$ en $t$ pasos o menos usando espacio $f(n)$. Se define $puede\_alcanzar(c_1, c_2, t)$:
- **Caso base ($t=1$)**: comprobar si $c_1=c_2$ o si $c_1$ alcanza $c_2$ en un paso..
- **Paso recursivo ($t\gt 1$)**: para cada configuración intermedia $c_m$ de $N$ de tamaño $f(n)$:
	- Ejecutar $puede\_alcanzar(c_1, c_m, t/2)$.
	- Ejecutar $puede\_alcanzar(c_m, c_2, t/2)$.
	- Si ambos aceptan, aceptar.

**Complejidad espacial**: Profundidad $\times$ Coste por nivel $= O(f(n)) \cdot O(f(n)) = O(f^2(n))$

## PSPACE-completitud
Un problema $L$ es $PSPACE\text{-}completo$ para $\le_p$ si:
- $L\in PSPACE$
- $\forall L' \in PSPACE, L' \le_p L$

Se exige reducción en tiempo polinómico $\le_p$ , más débil que $PSPACE$, para que la propia reducción no resuelva el problema difícil.

## TQBF es PSPACE-completo
$$TQBF = \{\langle \phi \rangle \mid \phi \text{ es una fórmula booleana totalmente cuantificada verdadera}\}$$
$\phi$ en Forma Normal Prenexa (FNP) (los cuantificadores ($\forall, \exists$) aparecen al principio, seguidos de una fórmula booleana) y se evalúa a 1 o 0.

### $TQBF \in PSPACE$
Existe un algoritmo determinista $evalua(\phi)$ que resuelve la fórmula:
- Si $\phi$ no tiene cuantificadores, evaluarla y devolver el valor.
- Si empieza por $\exists x$, devuelve 1 si al menos una de sus ramas devuelve 1. $evalua(\phi[x=0]) \lor evalua(\phi[x=1])$.
- Si empieza por $\forall x$, devuelve 1 si ambas ramas devuelven 1. $evalua(\phi[x=0]) \land evalua(\phi[x=1])$.

Con una pila de profundidad $O(n)$ (un nivel por variable) y tamaño $O(n)$ por nivel reutilizado por backtracking, usa $O(n^2)$ de espacio.

![[Pasted image 20261207171948.png]]

![[Pasted image 20261207172007.png]]

### $\forall L' \in PSPACE, L' \le_p TQBF$
Dada una mTD $M'$ que decide $L'$ en espacio $S(n) = n^c$ y a lo sumo $2^{d \cdot S(n)}$ pasos, ejecuta $genera\_tqbf(c_1, c_2, t)$ que construye la fórmula cuantificada:
- **Fallo**: imitar exactamente la recursión de Savitch. Duplica las llamadas recursivas en cada nivel y provoca un crecimiento $2^{O(s(n))}$. $$\exists c_m [genera\_tqbf(c_1, c_m, t/2) \land genera\_tqbf(c_m, c_2, t/2)]$$
- **Válido**: se usan variables universales $c_a$ y $c_b$ que validan los caminos:
	- **Caso base ($t=1$)**: generar la fórmula tipo Cook-Levin y comprobar si $c_1=c_2$ o si $c_1$ alcanza $c_2$ en un paso.
	- **Paso recursivo ($t\gt 1$)**: construir y devolver: $$\exists c_m \forall c_a \forall c_b [((c_a = c_1 \land c_b = c_m) \lor (c_a = c_m \land c_b = c_2)) \to genera\_tqbf(c_a, c_b, t/2)]$$

Complejidad: profundidad $O(s(n))\times O(s(n))$ símbolos añadidos por nivel. Da $O(s(n)^2)$, cumpliendo con $\le_p$.

## FORMULA-GAME es PSPACE-completo
$$FORMULA\text{-}GAME = \{\langle \phi \rangle \mid \text{el jugador } E \text{ tiene una estrategia ganadora para } \phi\}$$
En una fórmula FNP, $E$ elige valores para $\exists$ y $A$ para $\forall$ de izquierda a derecha. $E$ gana si el resultado final es 1, $A$ gana si es 0.

![[Pasted image 20261207172712.png]]

![[Pasted image 20261207172728.png]]

$FORMULA\text{-}GAME \in PSPACE\text{-}completo$ por reducción identidad $f(\phi) = \phi$ desde TQBF en tiempo $O(|\phi|)$. $\phi \in TQBF \iff E$ tiene una estrategia ganadora.

## GENERALIZED-GEOGRAPHY (GG) es PSPACE-completo
$$GG = \{\langle G, b \rangle \mid \text{J1 tiene una estrategia ganadora desde } b \text{ en el grafo dirigido } G\}$$
Turnos alternos moviendo una ficha por arcos sin repetir nodos. Pierde quien se queda sin salida.

![[Pasted image 20261207175614.png]]

### $GG \in PSPACE$
Se define $gana\_jugador(G, b, A)$ (siendo $A$ el conjunto de visitados, al inicio vacío) que calcula los sucesores no visitados: $$S=\{s \in V \mid (b,s) \in E,\  s \not\in A\}$$
- Si $S=\emptyset$, devolver FALSE (jugador actual no tiene opciones).
- Si alguna llamada recursiva $gana\_jugador(G, s, A\cup \{s\})$ devuelve FALSE (el rival pierde), devuelve TRUE, sino FALSE.

**Complejidad**: profundidad $O(|V|) \times$ memoria por nivel $O(|V|)$ (nodo actual, iterador y máscara de $A$). Usa $O(|V|^2)$.

### $FORMULA\text{-}GAME \le_p GG$
Se construye una función de reducción en tiempo polinómico que transforma una fórmula $\phi$ en un grafo $G$. $\phi=\exists x_1 \forall x_2\exists x_3\forall x_4\dots \exists x_n(\psi)$ alternando entre $\exists$ (J1) y $\forall$ (J2), empezando y acabando con $\exists$. Se crean variables ficticias para que tenga esa forma. $\psi$ tiene que estar en FNC.

El grafo tiene dos partes:
- **Parte izquierda del grafo**:
	- Un diamante por variable de $\phi$, conectado por un arco con el siguiente.
	- Se empieza arriba por J1. El lado izquierdo es TRUE y el derecho FALSE. No se puede volver atrás. Se van alternando entre J1 y J2.
	- Tras el último diamante (de J1), se llega al nodo final $c$ donde elige J2.
	
	![[Pasted image 20261207181628.png|165]]
	
- **Parte derecha del grafo**: 
	- $c$ se conecta con un nodo por cada cláusula que tenga $\phi$. Cada cláusula se conecta con 3 nodos de literal (uno por variable de la cláusula). cada uno conectado con el nodo del diamante correspondiente (TRUE izquierda y FALSE derecha).
	
	![[Pasted image 20261207181958.png|268]]

**Grafo completo**:
- **Si $\phi$ es FALSE (gana A)**: J2 selecciona la cláusula falsa. J1 elige cualquiera (son todas false) y se conecta con el lado del diamante no visitado, J2 se mueve a ese nodo y J1 se queda sin movimientos.
- **Si $\phi$ es TRUE (gana E)**: J2 selecciona cualquier cláusula (son todas true). J1 elige el literal true de esa cláusula y se conecta con el lado del diamante ya visitado, J2 se queda sin movimientos ya que ese nodo se visitó.

**Complejidad de reducción**: el número total de nodos $|V|$ y arcos $|E|$ es $O(l+m)$ siendo $l$ el número de literales y $m$ el número de cláusulas.

![[Pasted image 20261207183352.png]]

## Juegos de tablero: de PSPACE a EXP
- **Juegos PSPACE-completos**: juegos que poseen un límite polinómico de turnos/movimientos ($O(n^k)$). La profundidad del árbol es polinómica y se puede resolver haciendo una Búsqueda en Profundidad (DFS) reutilizando memoria.
- **Juegos EXP-completos**: juegos generalizados a tableros de $N \times N$ sin límite de movimientos.