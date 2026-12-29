# Complejidad espacio - L y NL
## Introducción
**Máquina de Turing Offline**: modelo para espacio sublineal con una cinta de entrada de solo lectura (no cuenta en el espacio) y una o más cintas de trabajo de lectura/escritura.

## L y NL
- $L = SPACE(\log n)$**:** Espacio logarítmico determinista.
- $NL = NSPACE(\log n)$**:** Espacio logarítmico no determinista.

$O(\log n)$ es el umbral mínimo para guardar contadores o punteros sobre una entrada de tamaño $n$. Una máquina con espacio $f(n) \ge \log n$ genera $2^{O(f(n))}$ configuraciones distintas, y el Teorema de Savitch se extiende directamente adaptando la configuración al modelo offline.

$PATH \in NL$: dado un grafo dirigido $G$ y nodos $s$ y $t$:
- Inicializamos $c=s$ y $i = 0$.
- Mientras $c \not= t \land i \le |V|$: elegir de forma no determinista un vecino $v$ de $c$, (arco $(c,v)$) y asignar $c=v$ y $i=i+1$.
- Si $c=t$, aceptar, sino rechazar.

Solo se guarda $c$ e $i$, $O(\log |V|)$ bits.

## NL-completitud
No se usan $\le_p$ porque todos los problemas en $NL$ están en $P$, así que bajo $\le_p$ todo problema no trivial de $NL$ sería reducible a cualquier otro.

**Transductor en espacio logarítmico**: mTD offline con entrada (lectura), trabajo de $O(\log n)$ celdas y salida (escritura sin retroceso). Por tener $O(\log n)$ celdas, da a lo sumo $2^{O(\log n)} = n^k$ pasos, luego $|f(w)| \le n^k$ (salida polinómica).

$A \le_{\log} B$ si existe una $f$ computable por un transductor en log-espacio tal que $\forall w \in \Sigma^*,\ w\in A \iff f(w) \in B$.

Un lenguaje $L$ es NL-completo si:
- $L \in NL$
- $\forall L' \in NL,\ L' \le_{\log} L$

**Teorema de cierre**: $A \le_{\log} B \land B\in L$, entonces $A \in L$.

Se sustituye espacio por tiempo. En lugar de guardar la cadena $f(w)$, $M_A$ integra los estados y transiciones de $M_f$ y $M_B$ en su control finito ($O(1)$) y recalcula el símbolo $f(w)_i$ cada vez que $M_B$ lo necesita. Su cinta de trabajo ($O(\log n)$ total) usa 5 pistas:
- Memoria de trabajo de $M_f$: $O(\log n)$ celdas.
- Memoria de trabajo de $M_B$: $O(\log|f(w)|)=O(\log n)$ celdas.
- Puntero $i$ (posición de la cabeza de $M_B$ sobre $f(w)$): $O(\log n)$ celdas.
- Contador $c$ (símbolos emitidos por $M_f$ hasta llegar a $i$): $O(\log n)$ celdas.
- Celda auxiliar con el símbolo actual $f(w)_i$: $O(1)$ celdas.

## PATH es NL-completo
**Tamaño máximo de una configuración (**$O(\log n) = c' \log_2 n$ **bits)**:
- **Estado**: $\lceil \log_2 |Q| \rceil = O(1)$ bits (número constante de estados).
- **Posición en la entrada**: $\lceil \log_2 n \rceil = O(\log n)$ bits (entrada mide $n$).
- **Contenido cinta de trabajo**: $c \cdot \log_2 n \times \lceil \log_2 |\Gamma| \rceil = O(\log n)$ bits.
- **Posición de la cabeza en la cinta de trabajo**: $\lceil \log_2 (c \log_2 n) \rceil = O(\log \log n)$ bits.

La función $f$ opera en espacio logarítmico:
- **Nodos**: un contador binario de $c' \log_2 n$ bits recorre de $00\dots0$ a $11\dots1$ e imprime en la salida las configuraciones legales de $N$ sobre $w$.
- **Arcos**: dos contadores anidados de $c' \log_2 n$ bits generan pares de configuraciones $(c_1, c_2)$ e imprimen el arco si $c_1 \to c_2$ es una transición válida (consultando el símbolo de $w$ apuntado por $c_1$).
- **$s$ y $t$**: imprime $s = \langle q_0, 1, \text{'\_'}, 1 \rangle$ y $t = \langle q_{\text{acc}}, 1, \text{'\_'}, 1 \rangle$ (modificando previamente $N$ para que borre la cinta de trabajo y devuelva las cabezas a 1 antes de aceptar)

## NL = co-NL
**Teorema de Immerman–Szelepcsényi**: demuestran que $NL = co\text{-}NL$. Se demuestra que $\overline{PATH} \in NL$ mediante conteo inductivo.

Subrutina $num\_alcanzables(G, s, c_i, i)$ no determinista que devuelve $c_{i+1}$ (nodos alcanzables desde $s$ en $\le i+1$ pasos).
- Para cada nodo candidato $v$, inicializa $cont = 0$ y $alcanzable = false$.
- Para cada nodo $u$, prueba de forma no determinista si $u$ es alcanzable en $\le i$ pasos. Si lo elige, verifica un camino de $s \to u$ en $\le i$ pasos (sino rechaza). $cont = cont + 1$ y si $u = v$ o $u \to v$, $alcanzable = true$.
- Si $cont \not= c_i$, rechaza (faltan o sobran nodos). Si $alcanzable = true$, suma 1 a $c_{i+1}$.

Funcionamiento de la mTnD para $\overline{PATH}$:
- Si $s=t$, rechazar.
- Calcula $c$ en $G$ llamando $n-1$ veces a $num\_alcanzables$ desde $c=1$ e $i=0$.
- Calcula $c_{sin\ t}$ en $G\ \backslash \{t\}$  llamando $n-2$ veces a $num\_alcanzables$ desde $c_{sin\ t}=1$ e $i=0$. 
- Si $c=c_{sin\ t}$, aceptar ($t$ no es alcanzable), sino rechaza.

Todas las variables son punteros/contadores de $O(\log n)$ bits.

## Relaciones entre clases de espacio y tiempo
- **Inclusión** $NL \subseteq P$: $PATH \in NL\text{-}completo$ respecto a $\le_{\log}$, toda reducción en $O(\log n)$ opera en tiempo polinómico, y $PATH \in P$, por cierre de P bajo $\le_p$, $NL \subseteq P$.
- **Cadena de inclusiones globales**: $$L \subseteq NL = co\text{-}NL \subseteq P \subseteq NP \subseteq PSPACE \subseteq EXP$$
- **Separaciones conocidas**: por el teorema de jerarquía de espacio, se sabe que $L \subsetneq PSPACE$. Como $TQBF\in PSPACE\text{-}completo$ respecto a $\le_{\log}$, se concluye que $TQBF \notin L$.