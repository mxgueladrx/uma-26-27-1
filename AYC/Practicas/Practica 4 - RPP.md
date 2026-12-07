# HAMPATH $\le_p$ Rural Postman Problem (RPP)
## 1. Definición del problema en forma de lenguaje
El Problema del Cartero Rural (Rural Postman Problem o RPP) es un problema clásico de optimización combinatoria y teoría de grafos que consiste en encontrar el recorrido cerrado más corto (o de menor coste) que atraviese al menos una vez un subconjunto específico de aristas obligatorias dentro de una red o grafo. 

Su versión de decisión pregunta si existe un recorrido cerrado que atraviese todas las aristas obligatorias con un coste total menor o igual a un umbral dado $K$:
$$ RPP=\{\langle G,R,w,K\rangle \mid G=(V,E)\text{ es un grafo dirigido, }R\subseteq E,\ w:E\rightarrow \mathbb{N}, \\ \text{ y }G\text{ admite un recorrido cerrado }W\text{ tal que }R\subseteq W\text{ y }\sum _{e\in W}w(e)\le K\} $$
Donde:

- $G = (V, E)$: grafo dirigido compuesto por un conjunto de vértices $V$ y un conjunto de aristas dirigidas $E$.
- $R \subseteq E$: subconjunto de aristas requeridas que deben ser visitadas obligatoriamente.
- $w: E \to \mathbb{N}$: función de costos (o pesos) que asigna un número natural a cada arista del grafo.
- $K$: presupuesto o costo total máximo permitido para el recorrido.
- $W$: recorrido cerrado en $G$ que empieza y termina en el mismo vértice, pasando al menos una vez por cada arista de $R$.

### Ejemplo
Dado el siguiente grafo $G$ con $V = \{1, 2, 3\}$ y $E = \{(1,2), (2,3), (3,1)\}$, todas con costo $w(e) = 1$.

```mermaid
graph LR 
	1((1)) -->|1| 2((2)) 
	2 -->|1| 3((3)) 
	3 -->|1| 1
```

- **Ejemplo válido**: definimos el conjunto de aristas requeridas $R = \{(1,2), (2,3)\}$ y umbral $K = 3$. El circuito $W=(1\to2\to3\to1)$ recorre todas las aristas de $R$ con un coste total de $3 \le K$. Por lo que $\langle G,R,w,K\rangle \in RPP$.
- **Ejemplo inválido**: definimos el conjunto de aristas requeridas $R = \{(1,2), (2,3)\}$ y umbral $K = 2$. Para cubrir $(1,2)$ y $(2,3)$ y retornar al origen $1$, la longitud mínima de cualquier circuito cerrado es $3 > K=2$, por lo que $\langle G,R,w,K\rangle \not\in RPP$.

### Campo de aplicación
La versión de decisión del RPP determina si es viable cubrir un conjunto de tramos obligatorios $R$ sin superar un límite máximo $K$:

- **Servicios urbanos y logística**: comprobar si un camión de basura, quitanieves o repartidor puede cubrir las calles asignadas $R$ dentro de su jornada laboral o límite de combustible $K$.
- **Drones y robótica**: verificar si la autonomía de batería $K$ alcanza para inspeccionar un tramo de red eléctrica o tubería $R$ y regresar a la base.
- **Pruebas de software (testing)**: determinar si existe una secuencia de ejecución que pruebe ciertas transiciones críticas $R$ dentro de un límite de pasos o tiempo $K$.
- **Bioinformática**: comprobar si se puede ensamblar una secuencia de ADN que contenga fragmentos obligatorios $R$ dentro de una longitud máxima $K$.

## 2. Demostración de pertenencia a NP ($RPP \in NP$)
Para demostrar que $RPP \in NP$, usaremos un verificador $V$ determinista en tiempo polinómico (mTD). Dado el certificado $c$ para $\langle G, R, w, K \rangle$ consiste en una secuencia ordenada de aristas $c = (e_1, e_2, \dots, e_m)$ de $E$ que representa el recorrido cerrado propuesto.

Algoritmo de $V$ sobre la entrada $\langle \langle G, R, w, K \rangle, c \rangle$:
1. Verificar que para todo $i \in \{1, \dots, m\}$, $e_i \in E$ y que cada arista $e_i$ sea adyacente a $e_{i+1}$ (y $e_m$ a $e_1$). Si la secuencia no forma un recorrido continuo y cerrado en $G$, rechazar.
2. Comprobar que todas las aristas del conjunto $R$ aparezcan al menos una vez dentro del certificado $c$ ($R \subseteq c$). Si alguna arista $e \in R$ no está en $c$, rechazar.
3. Calcular la suma de los costos/pesos de las aristas del certificado: $$C_{total} = \sum_{i=1}^{m} w(e_i)$$
	Si $C_{total} \le K$, aceptar, en caso contrario, rechazar.

Complejidad temporal de $V$:
1. $O(|c|)$: se recorre la secuencia de $|c|$ aristas verificando de manera secuencial que cada arista pertenezca a $E$ y que los vértices conecten adecuadamente con la arista siguiente.
2. $O(|R| · |c|)$: se comprueba que cada una de las $|R|$ aristas obligatorias aparezca al menos una vez dentro del certificado $c$.
3. $O(|c|)$: se realiza la suma acumulada de los pesos $w(e_i)$ de las $|c|$ aristas del certificado y se realiza una comparación final de costo con la cota $K$.

La complejidad temporal de $V$ es $O(|R| \cdot |c|)$, el algoritmo del verificador determinista se ejecuta en tiempo polinómico.

## 3. Demostración de NP-completitud mediante reducción ($HAMPATH \le_p RPP$)
El problema $HAMPATH$ se define de la siguiente forma (ya lo hemos estudiado, así que no lo vamos a explicar): $$HAMPATH = \{ \langle G, s, t \rangle \mid G \text{ es un grafo dirigido que contiene un camino hamiltoniano de } s \text{ a } t \}$$
- **Ejemplo válido:** un grafo $G_H$ con nodos $\{s, a, t\}$ y aristas $\{(s,a), (a,t)\}$. El camino $s \to a \to t$ visita todos los vértices exactamente una vez.
- **Ejemplo inválido:** un grafo con los mismos nodos pero solo aristas $\{(s,t), (a,t)\}$. No existe camino desde $s$ que visite $a$ y termine en $t$.

Se sabe que $HAMPATH \in NPC$, por lo que si se encuentra una reducción en tiempo polinomial de $HAMPATH \le_p RPP$ y $RPP\in NP$, entonces $RPP \in NPC$.

### Gadget de reducción
Dada una instancia de HAMPATH $\langle G_H, s, t \rangle$ con $V_H = \{v_1, v_2, \dots, v_n\}$ ($n = |V_H|$) y $E_H$ ($m = |E_H|$):
1. **Construcción de los nodos y aristas de** $G_{RPP}$:
    - Para cada vértice original $v \in V_H$, se crea un par de nodos $(v_{in}, v_{out})$ unidos por una arista dirigida requerida $e_v = (v_{in}, v_{out})$ con costo $w(e_v) = 1$.
    - Para cada arista original $(u, v) \in E_H$, se añade una arista dirigida no requerida $(u_{out}, v_{in})$ con costo $w = 1$.
    - Se añade una arista requerida de cierre $e_{cierre} = (t_{out}, s_{in})$ con costo $w(e_{cierre}) = 1$.
2. **Definición de conjuntos y cotas en RPP**:
    - **Conjunto de aristas requeridas**: $R = \{ (v_{in}, v_{out}) \mid v \in V_H \} \cup \{ (t_{out}, s_{in}) \}$. Note que $|R| = n + 1$.
    - **Cota máxima de costo**: $K = 2n$.

### Ejemplo válido
Dado el siguiente grafo $G$ con $V = \{s, a, t\}$ y $E = \{(s,a), (a,t)\}$. Tenemos un total de $n=3$ nodos.

```mermaid
graph LR 
	s((s)) --> a((a)) 
	a --> t((t))
```

La construcción del grafo $G_{RPP}$ se construye como se indicó antes:

```mermaid
graph LR 
	s_in((s_in)) ==>|1| s_out((s_out))
	a_in((a_in)) ==>|1| a_out((a_out))
	t_in((t_in)) ==>|1| t_out((t_out))
	s_out -.->|1| a_in
	a_out -.->|1| t_in
	t_out ==>|1| s_in
```

Las aristas requeridas $R=\{(s\_in, s\_out),(a\_in, a\_out), (t\_in, t\_out),(t\_out, s\_in)\}$, las aristas continuas, que son $n+1$ aristas. Las aristas discontinuas son opcionales.

Recorrido en $G_{RPP}$: $s\_in \to s\_out \to a\_in \to a\_out \to t\_in \to t\_out \to s\_in$.
Número de aristas atravesadas: 4 requeridas + 2 de conexión = $6 = 2(3) \le K=6$.

### Ejemplo inválido
Si $G_H$ no tiene camino hamiltoniano, cualquier circuito en $G_{RPP}$ que obligue a repetir nodos o dar rodeos adicionales superará la cota $K = 2n$, haciendo que la respuesta en RPP sea falsa.

### Demostración de la doble implicación
$(\implies)$ Supongamos que $\langle G_H, s, t \rangle \in HAMPATH$:
- Existe un camino hamiltoniano $P = (s = v_1, v_2, \dots, v_n = t)$ en $G_H$ que visita los $n$ vértices sin repetición.
- Construimos el circuito $W$ en $G_{RPP}$ intercalando las aristas requeridas de vértice y las aristas de conexión: $$W = (s_{in} \to s_{out} \to {v_2}_{in} \to {v_2}_{out} \to \dots \to t_{in} \to t_{out} \to s_{in})$$
- El circuito $W$ atraviesa las $n$ aristas de los vértices, la arista $e_{cierre}$, y $n-1$ aristas de conexión entre vértices.
- El costo total es $n + 1 + (n - 1) = 2n = K$.
- Como $W$ cubre todo $R$ y su costo es $2n \le K$, la instancia $\langle G_{RPP}, R, w, K \rangle \in RPP$.

$(\impliedby)$ Supongamos que $\langle G_{RPP}, R, w, K \rangle \in RPP$:
- Existe un circuito cerrado $W$ que cubre las $n+1$ aristas de $R$ con costo total $\le 2n$.
- Cada arista de $R$ tiene costo 1, por lo que consumir las aristas requeridas cuesta exactamente $n+1$.
- El presupuesto restante para desplazarse entre las aristas requeridas es de máximo $2n - (n+1) = n-1$ aristas de conexión.
- Para conectar las $n+1$ aristas de $R$ en un circuito cerrado se necesitan al menos $n-1$ aristas de transición. Por ende, $W$ usa exactamente $n-1$ aristas de transición, lo que impide repetir vértices o dar ciclos secundarios.
- Esto implica que el recorrido visita los nodos en la secuencia $s_{in} \to s_{out} \dots \to t_{in} \to t_{out}$, correspondiendo a un camino hamiltoniano directo desde $s$ hasta $t$ **en** $G_H$.

### Complejidad temporal de la transformación
La función de reducción $f$ construye $G_{RPP}$ creando $2n$ vértices y $2n + m + 1$ aristas. Este procedimiento realiza operaciones elementales de copia y formateo en tiempo $O(n + m)$, lo cual es estrictamente polinómico con respecto al tamaño de la entrada original.

## 4. Preguntas en formato test
### Pregunta 1
En la reducción de HAMPATH a RPP, cada vértice original $v$ se sustituye por dos nodos, $(v\_in, v\_out)$, unidos por una arista interna. ¿A qué conjunto pertenece esta arista interna y cuál es su función principal?
- A) Pertenece a las aristas opcionales y sirve para reducir el coste total del circuito.
- B) Pertenece a las aristas requeridas y obliga al recorrido a atravesar cada vértice original al menos una vez. (correcta)
- C) Pertenece a las aristas requeridas y permite que el cartero visite el mismo vértice varias veces sin penalización.
- D) Pertenece a las aristas opcionales y actúa como puente entre el vértice de inicio s y el final t.

### Pregunta 2
Si el grafo original de HAMPATH tiene 5 vértices ¿cuál será el coste umbral K que se fija en la instancia del RPP?
- A) K = 5
- B) K = 7
- C) K = 10 (correcta)
- D) K = 8

### Pregunta 3
¿Qué ocurriría en la reducción si una instancia de $RPP$ utilizara un costo total menor a $2n$?
- A) Indicaría que el grafo tiene más de un camino hamiltoniano.
- B) Es imposible, ya que requiere un mínimo de $2n$ aristas de costo 1. (correcta)
- C) Demostraría que $P = NP$ de manera directa.
- D) Implicaría que el verificador determinista no opera en tiempo polinómico.

## 5. Referencias
- **Sipser, M.** (2013). _Introduction to the Theory of Computation_ (3rd ed.). Cengage Learning.
- **Garey, M. R., & Johnson, D. S.** (1979). _Computers and Intractability: A Guide to the Theory of NP-Completeness_. W. H. Freeman & Co.
- Material docente del curso: _10-Complejidad Tiempo--NPC_ejemplos.pdf_ y _08-Complejidad Tiempo--NP.pdf_.

### Uso de IA Generativa
1. **Herramienta utilizada**: Gemini Notebook 
2. **Propósito del uso**: 
	- Asistencia en la resolución formal y estructuración adaptándolo estrictamente a los apartados de la rúbrica solicitada.
3. **Prompts o instrucciones proporcionadas**: 
	- "Explícame el problema RPP con un ejemplo"
	- "Explícame como funciona el gadget de reducción de forma clara y sencilla de entender"
	- "Explica la complejidad temporal de cada paso muy brevemente y de la maquina verificadora final"
4. **Uso del contenido generado**: 
	- Redacción de la definición del problema en forma de lenguaje de decisión ($RPP$), junto con sus ejemplos sencillos (válidos/inválidos) y campos de aplicación real.
	- Generación de grafos ilustrativos de las instancias del gadget (válida e inválida).
	- Desarrollo del gadget $HAMPATH \le_p RPP$, demostración de doble implicación y complejidad polinómica.
5. **Revisión y edición**: 
	- Se eliminó la comprobación errónea $|c| \le K$ del Paso 1 del verificador, ajustándola a la acotación polinómica del certificado respecto al grafo y pasando la evaluación de $K$ a la suma acumulada de pesos en el Paso 3.
	- Se sintetizaron las complejidades temporales ($O(|c|)$, $O(|R| \cdot |c|)$) y se verificó la coherencia formal de las demostraciones.