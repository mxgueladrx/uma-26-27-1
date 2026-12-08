# Complejidad espacio - L y NL
## Introducción
**Máquina de Turing Offline**: se usa para definir complejidades sublineales en espacio (como el espacio logarítmico), la cual dispone de una cinta de entrada de solo lectura (cuyo tamaño no computa dentro del límite de espacio) y una o más cintas de trabajo de lectura/escritura.

## L y NL
- $L = SPACE(\log n)$**:** Espacio logarítmico determinista.
- $NL = NSPACE(\log n)$**:** Espacio logarítmico no determinista.

$O(\log n)$ es el umbral mínimo que permite realizar operaciones críticas como contadores o punteros sobre una entrada de tamaño $n$ (una dirección de memoria requiere $\log_2 n$ bits).

Una máquina que opera en espacio $f(n)$ sobre una entrada $w$ de longitud $n$ genera a lo sumo $c · n · 2^{O(f(n))}$ configuraciones distintas. Para $f(n) \ge \log n$, el Teorema de Savitch se extiende directamente adaptando la definición de configuración al modelo offline.

$PATH \in NL$: dado un grafo dirigido $G$ y nodos $s$ y $t$:
- Inicializamos $c=s$ y $i = 0$.
- Mientras $c \not= t \land i \le |V|$: elegir de forma no determinista un nodo $v$ tal que $(c,v)$ sea un arco de $G$ y asignar $c=v$ y $i=i+1$.
- Si $c=t$, aceptar, sino rechazar.

El nodo $c$ requiere $O(\log |V|)$ bits, y $|V|$ requiere $O(\log |V|)$.

## NL-completitud
$\le_p$ no sirve para clasificar problemas dentro de $NL$ porque podría resolver problemas más difíciles que los de la propia clase $NL$, haciendo que todos los problemas no triviales de $NL$ fuesen reducibles entre sí.

**Transductor en espacio logarítmico**: mTD offline con una cinta de entrada (lectura), cinta de trabajo de $O(\log n)$ celdas y una cinta de salida (escritura). Se consigue $n$ configuraciones (pasos).

$A \le_{\log} B$ si existe una $f$ computable por un transductor en espacio logarítmico tal que $\forall w \in \Sigma^*,\ w\in A \iff f(w) \in B$.

Un lenguaje $L$ es NL-completo si:
- $L \in NL$
- $\forall L' \in NL,\ L' \le_{\log} L$

**Teorema de cierre**: $A \le_{\log} B \land B\in L$, entonces $A \in L$.

Se sustituye espacio por tiempo. En lugar de guardar la cadena $f(w)$, $M_A$ recalcula el símbolo individual $f(w)_i$ que $M_B$ necesite en cada paso, repitiendo $M_f$ las veces que haga falta.

Memoria de $M_A$. Espacio $O(\log n)$:
- Memoria de trabajo de $M_f$. $O(\log n)$ celdas.
- Memoria de trabajo de $M_B$. $O(\log|f(w)|)=O(\log n)$ celdas.
- Puntero $i$ que representa la posición de la cabeza de $M_B$ sobre $f(w)$. $O(\log n)$ celdas.
- Contador $c$ que cuenta los símbolos emitidos por $M_f$ durante el recálculo hasta alcanzar la posición $i$. $O(\log n)$ celdas.
- Celda que contiene el símbolo actual $f(w)_i$. $O(1)$ celdas.

## PATH es NL-completo
Tamaño máximo de bits:
- **Estado**: $\lceil \log_2 |Q| \rceil = O(1)$ bits (número constante de estados).
- **Posición de la cabeza en la entrada**: $\lceil \log_2 n \rceil = O(\log n)$ bits (entrada mide $n$).
- **Contenido de la cinta de trabajo**: $c \cdot \log_2 n \times \lceil \log_2 |\Gamma| \rceil = O(\log n)$ bits (no se usa más de $c \cdot \log_2 n$ celdas y hay un número constante de símbolos $\lceil \log_2 |\Gamma| \rceil$).
- **Posición de la cabeza en la cinta de trabajo**: $\lceil \log_2 (c \log_2 n) \rceil = O(\log \log n)$ bits (a lo sumo $c \cdot \log_2 n$ celdas).
- **Longitud total de una configuración**: $O(\log n) = c' \log_2 n$.

La función $f$ opera en espacio logarítmico:
- **Generación de nodos**: un contador binario de $c' \log_2 n$ bits recorre desde $00\dots0$ incrementando de 1 en 1. Si la cadena representa una configuración legal de $N$ sobre $w$, se imprime en la cinta de salida.
- **Generación de arcos**: dos contadores anidados de $c' \log_2 n$ bits generan todos los pares de configuraciones $(c_1, c_2)$. Para cada par, comprueba si $c_1 \to c_2$ es una transición válida leyendo el símbolo de $w$ en la posición indicada por el puntero de entrada contenido en $c_1$. Si es legal, imprime el arco $(c_1, c_2)$ en la salida.
- **Generación de $s$ y $t$**: imprime la configuración inicial $s = \langle q_0, 1, \text{'\_'}, 1 \rangle$ y la de aceptación $t = \langle q_{\text{acc}}, 1, \text{'\_'}, 1 \rangle$.

## NL = co-NL
**Teorema de Immerman–Szelepcsényi**: demuestran que NL es igual a co-NL.

Se define la subrutina $num\_alcanzables$ no determinista que recibe el grafo $G$, longitud de paso $i$ y número exacto $c_i$ nodos alcanzables desde $s$ en $\le i$ pasos. Devuelve $c_{i+1}$.
- Para cada nodo candidato $v$ del grafo:
	- Recorre todos los nodos $u$ adivinando de forma no determinista cuáles son alcanzables desde $s$ en $\le i$ pasos y comprueba que hay un camino hasta ellos.
	- Cuenta cuántos nodos $u$ válidos encuentra. Si no coincide con $c_i$, rechaza.
	- Si algún $u$ es igual a $v$ o conecta con $v$, marca que $v$ es alcanzable en $\le i+1$ pasos y suma 1 al contador final.
- Devuelve $c_{i+1}$.

Funcionamiento de la mTnD para $\overline{PATH}$:
- Si $s=t$, rechazar.
- Partiendo de $c=1$, llama $n-1$ veces a $num\_alcanzables$ sobre $G$.
- Repite ese mismo sin tener en cuenta el nodo $t$ ($c_{sin\ t}$).
- Si $c=c_{sin\ t}$, quitar $t$ no cambió nada (no se podía llegar a él) y acepta, sino rechaza.

Solo se almacenan contadores y punteros de nodos que ocupan $O(\log n)$ bits, demostrando que $\overline{PATH} \in NL$, entonces NL = co-NL.

## Relaciones entre clases de espacio y tiempo
- **Inclusión** $NL \subseteq P$: como PATH es NL-completo y la reducción $\le_{\log}$ de cualquier lenguaje de NL a PATH opera en tiempo polinómico, al ser $PATH \in P$ se deduce directamente que $NL \subseteq P$.
- **Cadena de inclusiones globales**: $$L \subseteq NL = co\text{-}NL \subseteq P \subseteq NP \subseteq PSPACE \subseteq EXP$$
- **Separaciones conocidas**: por el teorema de jerarquía de espacio, se sabe que $L \subsetneq PSPACE$. Como TQBF es PSPACE-completo respecto a $\le_{\log}$, se concluye que $TQBF \notin L$.