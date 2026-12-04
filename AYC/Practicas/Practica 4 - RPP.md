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

- **Ejemplo válido**: definimos el conjunto de aristas requeridas $R = \{(1,2), (2,3)\}$ y umbral $K = 3$. El circuito $W=(1\rightarrow2\rightarrow3\rightarrow1)$ recorre todas las aristas de $R$ con un coste total de $3 \le K$. Por lo que $\langle G,R,w,K\rangle \in RPP$.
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
Como ya sabemos, $HAMPATH \in NPC$, por lo que si encontramos una reducción en tiempo polinomial de $HAMPATH \le_p RPP$ y $RPP\in NP$, entonces $RPP \in NPC$.

### Gadget de reducción
