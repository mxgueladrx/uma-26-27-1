# Complejidad espacio - PSPACE
## Introducción
$$ SPACE(s(n))=\{L\mid L \text{ se decide en espacio } O(s(n)) \text{ por una mTD}\} \\ NSPACE(s(n))=\{L\mid L \text{ se decide en espacio } O(s(n)) \text{ por una mTnD}\} $$
- $PSPACE = \bigcup_{k \ge 1} SPACE(n^k)$**:** Espacio polinómico determinista.

## Clase PSPACE
SAT se puede resolver en espacio lineal $O(n)$ con una mTD: dado $\phi$ con $m$ variables, para cada asignación de verdad a las variables, se evalúa $\phi$, y si da TRUE alguna vez, se acepta, sino rechazar.

**Teorema de Savitch**: para cualquier función $f: \mathbb{N} \to \mathbb{R}^+$: $$NSPACE(f(n)) \subseteq SPACE(f^2(n))$$
Dado que el cuadrado de un polinomio sigue siendo un polinomio, $PSPACE = NPSPACE$.

**Demostración**: dado una mTnD $N$ que decide un lenguaje es espacio $f(n)$, se construye una mTD $M$ en espacio $O(f^2(n))$.

**Estrategia de alcanzabilidad**: se comprueba si $N$ puede pasar de una configuración $c_1$ a $c_2$ en $t$ pasos o menos usando espacio $f(n)$. 

Se define el método $puede\_alcanzar(c_1, c_2, t)$:
- **Caso base ($t=1$)**: comprobar si $c_1=c_2$ o si $c_1$ alcanza $c_2$ en un paso según la función de transición de $N$.
- **Paso recursivo ($t\gt 1$)**: para cada configuración intermedia $c_m$ de $N$ de tamaño $f(n)$:
	- Ejecutar $puede\_alcanzar(c_1, c_m, t/2)$.
	- Ejecutar $puede\_alcanzar(c_m, c_2, t/2)$.
	- Si ambos aceptan, aceptar.

**Complejidad espacial**:
- **Profundidad de la recursión (búsqueda en profundidad)**: como el parámetro $t$ inicial es $2^{d \cdot f(n)}$ y se divide por 2 en cada nivel, la pila alcanza una profundidad máxima de $O(f(n))$ niveles.
- **Coste por nivel:** Guardar las configuraciones del nivel ($c_1, c_2, c_m, t$) ocupa $O(f(n))$ espacio.
- **Espacio total:** Profundidad $\times$ Coste por nivel $= O(f(n)) \cdot O(f(n)) = O(f^2(n))$

## PSPACE-completitud
Un problema $L$ es PSPACE-completo para $\le_p$ si:
- $L\in PSPACE$
- $\forall L' \in PSPACE, L' \le_p L$

Para definir problemas completos en cualquier clase, el modelo de reducción debe ser estrictamente más limitado que el modelo de la propia clase. Si la reducción pudiera usar espacio polinómico, la propia reducción resolvería los problemas difíciles en lugar de reducirlos.

## TQBF es PSPACE-completo
$$TQBF = \{\langle \phi \rangle \mid \phi \text{ es una fórmula booleana totalmente cuantificada verdadera}\}$$
- **Forma Normal Prenexa (FNP)**: los cuantificadores ($\forall, \exists$) aparecen al principio, seguidos de una fórmula booleana.
- Una fórmula TQBF se evalúa de forma absoluta a VERDADERO (1) o FALSO (0).

### $TQBF \in PSPACE$
Existe un algoritmo determinista $evalua(\phi)$ que resuelve la fórmula:
- Si $\phi$ no tiene cuantificadores, evaluarla y devolver el valor.
- Si empieza por $\exists x$, devuelve 1 si al menos una de sus ramas devuelve 1. $evalua(\phi[x=0]) \lor evalua(\phi[x=1])$.
- Si empieza por $\forall x$, devuelve 1 si ambas ramas devuelven 1. $evalua(\phi[x=0]) \land evalua(\phi[x=1])$.

Usa una pila de recursión de profundidad $O(n)$. Al reutilizar el espacio liberado por la subida de pila (_backtracking_), el espacio total ocupado es $O(n^2)$.

![[Pasted image 20261207171948.png]]

![[Pasted image 20261207172007.png]]

### $\forall L' \in PSPACE, L' \le_p TQBF$
Dada una mTD $M'$ que decide $L'$ en espacio $S(n) = n^c$ ejecutando a lo sumo $2^{d \cdot S(n)}$ pasos, se diseña una reducción $genera\_tqbf(c_1, c_2, t)$ que construye la fórmula cuantificada:
- **Fallo**: imitar exactamente la recursión de Savitch expresada en lógica. Duplica las llamadas recursivas en cada nivel, provocando un crecimiento de tamaño $2^{O(s(n))}$. $$\exists c_m [genera\_tqbf(c_1, c_m, t/2) \land genera\_tqbf(c_m, c_2, t/2)]$$
- **Válido**: se usan variables universales $c_a$ y $c_b$ que validan los caminos:
	- **Caso base ($t=1$)**: generar la fórmula tipo Cook-Levin y comprobar si $c_1=c_2$ o si $c_1$ alcanza $c_2$ en un paso.
	- **Paso recursivo ($t\gt 1$)**: construir y devolver: $$\exists c_m \forall c_a \forall c_b [((c_a = c_1 \land c_b = c_m) \lor (c_a = c_m \land c_b = c_2)) \to genera\_tqbf(c_a, c_b, t/2)]$$

**Análisis de reducción**:
- Profundidad de recursión $O(s(n))$.
- En cada nivel se incrementa la fórmula en $O(s(n))$ símbolos para declarar los cuantificadores y la comparación de configuraciones.
- Tamaño total de la fórmula generada $O(s(n)^2)$.
- La mTD que construye la fórmula trabaja en tiempo $O(s(n)^2)$, cumpliendo $\le_p$.

## FORMULA-GAME es PSPACE-completo
$$FORMULA\text{-}GAME = \{\langle \phi \rangle \mid \text{el jugador } E \text{ tiene una estrategia ganadora para } \phi\}$$
**Reglas**:
- Dada una fórmula en FNP, los jugadores asignan valores por turnos a las variables de izquierda a derecha.
- $E$ escoge los valores de las variables ligadas a $\exists$.
- $A$ escoge los valores de las variables ligadas a $\forall$.
- Al finalizar todas las elecciones, $E$ gana si la fórmula es verdadera (1); $A$ gana si es falsa (0).

![[Pasted image 20261207172712.png]]

![[Pasted image 20261207172728.png]]

FORMULA-GAME es PSPACE-completo: se demuestra mediante la reducción identidad $f(\phi) = \phi$ desde TQBF en tiempo $O(|\phi|)$. Que la fórmula TQBF sea verdadera es lógicamente equivalente a que $E$ tenga una estrategia ganadora.

## GENERALIZED-GEOGRAPHY (GG) es PSPACE-completo
$$GG = \{\langle G, b \rangle \mid \text{el jugador 1 tiene una estrategia ganadora sobre } (G, b)\}$$
Juego de las palabras encadenadas modelado sobre un grafo dirigido $G=(V,E)$ y un nodo de inicio $b$. Dos jugadores mueven alternadamente una ficha a través de los arcos dirigidos. Ningún nodo puede ser visitado más de una vez. El primer jugador que se queda sin movimientos válidos pierde la partida.

![[Pasted image 20261207175614.png]]

### $GG \in PSPACE$
Definimos la variable $A$ como un conjunto vacío de visitados. El algoritmo determinista $gana\_jugador(G, b, A)$ determina si existe estrategia ganadora explorando el árbol de decisiones.
- Calculamos en $S$ los sucesores de $b$ (aún no visitados en $A$): $$S=\{s \in V \mid (b,s) \in E,\  u \not\in A\}$$
- Si $S=\emptyset$, devolver FALSE (jugador actual no tiene opciones).
- Para cada nodo de $S$, llamar a $gana\_jugador(G,s, A\cup \{s\})$ y si la salida es FALSE, devolver TRUE, sino continuar.
- Devolver FALSE (no se ha encontrado opción de ganar).

**Complejidad espacial**: 
- **Profundidad recursiva**: $O(|V|)$, ya que en cada turno se consume un nodo no visitado.
- **Memoria por nivel**: registra el nodo actual, los vecinos y la máscara de nodos visitados $A$, lo que ocupa $O(|V|)$ espacio.
- **Espacio total**: $O(|V|^2)$.

### $FORMULA\text{-}GAME \le_p GG$
Se construye una función de reducción en tiempo polinómico que transforma una fórmula $\phi$ en un grafo $G$. $\phi=\exists x_1 \forall x_2\exists x_3\forall x_4\dots \exists x_n(\psi)$ empiezan y acaban con $\exists$ y se va alternando entre $\exists$ (J1) y $\forall$ (J2). Si no tiene esa forma, se crean variables ficticias para que tenga esa forma. $\psi$ tiene que estar en FNC.

El grafo tiene dos partes:
- **Parte izquierda del grafo**:
	- Un diamante por variable de $\phi$, conectado por un arco con el siguiente.
	- El juego comienza en el primer nodo superior. El lado izquierdo es TRUE y el derecho FALSE. No se puede volver atrás. Se van alternando entre J1 y J2.
	- El último diamante es del J1 y el J2 elije como salir del nodo $c$ (buscando una cláusula falsa)
	
	![[Pasted image 20261207181628.png]]
	
- **Parte derecha del grafo**: 
	- Se crean tantos nodos como cláusulas tenga $\phi$. Cada uno se conecta con 3 nodos (uno por variable de la cláusula).
	- J2 elige un nodo de cláusula (falsa, J1 se bloquea). Si son todas verdaderas, J2 se bloquea.
	![[Pasted image 20261207181958.png]]

**Grafo completo**:
- Se conectan cada nodo de variables de cláusulas con los nodos de los diamantes según corresponda (TRUE izquierda y FALSE derecha).
- **Si $\phi$ es FALSE (gana A)**: J2 selecciona la cláusula falsa. J1 elige cualquiera (son todas false) y se conecta con el lado del diamante no visitado, J2 se mueve a ese nodo y J1 se queda sin movimientos.
- **Si $\phi$ es TRUE (gana E)**: J2 selecciona cualquier cláusula (son todas true). J1 elige el literal true de esa cláusula y se conecta con el lado del diamante ya visitado, J2 se queda sin movimientos ya que ese nodo se visitó.

**Complejidad de reducción**: el número total de nodos $|V|$ y arcos $|E|$ es $O(l+m)$ siendo $l$ el número de literales y $m$ el número de cláusulas.

![[Pasted image 20261207183352.png]]

## Juegos de tablero: de PSPACE a EXP
- **Juegos PSPACE-completos**: juegos que poseen un límite polinómico de turnos/movimientos ($O(n^k)$). Debido a este límite, la profundidad del árbol del juego es polinómica y se puede resolver deterministamente en espacio polinómico haciendo una Búsqueda en Profundidad (DFS) reutilizando la memoria.
- **Juegos EXP-completos**: juegos generalizados a tableros de $N \times N$ sin límite de movimientos.