# 3SAT $\le_p$ MCPP
---

**Nota**: por indicación del profesor, la demostración de NP-completitud para MCPP se realiza mediante una reducción directa a partir de $3SAT \le_p MCPP$, empleando la construcción formal de gadgets propuesta por Christos H. Papadimitriou (1976) (_On the Complexity of Edge Traversing_), en lugar de reducir a partir de RPP.

---
## 1. Definición del problema en forma de lenguaje
El Problema del Cartero Chino Mixto (Mixed Chinese Postman Problem o MCPP) es un problema clásico de optimización combinatoria y teoría de grafos que consiste en encontrar el recorrido cerrado más corto (o de menor coste) que atraviese al menos una vez todas las aristas (no dirigidas) y arcos (dirigidos) de una red o grafo mixto.

Su versión de decisión pregunta si existe un recorrido cerrado que atraviese todos los elementos del grafo mixto con un coste total menor o igual a un umbral dado $K$:
$$MCPP=\{\langle G,w,K\rangle \mid G=(V,E \cup A)\text{ es un grafo mixto, } w: (E \cup A)\rightarrow \mathbb{N}, \\ \text{y }G\text{ admite un recorrido cerrado }W\text{ tal que todo } e \in (E \cup A) \text{ se recorre en } W \text{ y }\sum _{e\in W}w(e)\le K\}$$
Donde:

- $G = (V, E \cup A)$: grafo mixto compuesto por un conjunto de vértices $V$, un conjunto de aristas no dirigidas $E$ (de dos sentidos) y un conjunto de arcos dirigidos $A$ (de sentido único).
- $w: (E \cup A) \to \mathbb{N}$: función de costos (o pesos) que asigna un número natural a cada arista o arco del grafo.
- $K$: presupuesto o costo total máximo permitido para el recorrido.
- $W$: recorrido cerrado en $G$ que empieza y termina en el mismo vértice, pasando al menos una vez por cada arista de $E$ y por cada arco de $A$.

### Ejemplo
Dado el siguiente grafo mixto $G$ con $V = \{1, 2, 3\}$, una arista no dirigida $E = \{\{1,2\}\}$ con costo $w(\{1,2\}) = 1$, y dos arcos dirigidos $A = \{(2,3), (3,1)\}$ con costo $w(e) = 1$ cada uno.

```mermaid
graph LR 
	1((1)) ---|1| 2((2)) 
	2 -->|1| 3((3)) 
	3 -->|1| 1
```

- **Ejemplo válido**: definimos el umbral $K = 3$. El circuito $W=(1\to2\to3\to1)$ atraviesa la arista no dirigida $\{1,2\}$ (en sentido de $1$ a $2$) y los arcos dirigidos $(2,3)$ y $(3,1)$, cubriendo todo $E \cup A$ con un coste total de $1+1+1 = 3 \le K$. Por lo que $\langle G,w,K\rangle \in MCPP$.
- **Ejemplo inválido**: definimos el umbral $K = 2$. Para cubrir la totalidad de aristas y arcos en $E \cup A$ y retornar al origen $1$, la longitud mínima de cualquier circuito cerrado es $3 > K=2$, por lo que $\langle G,w,K\rangle \not\in MCPP$.

### Campo de aplicación
La versión de decisión del MCPP determina si es viable dar cobertura completa a una red vial o de transporte mixta sin superar un límite máximo de recursos $K$:

- **Servicios urbanos**: comprobar si camiones de basura, quitanieves o barredoras pueden cubrir todas las calles de un municipio dentro de un límite de tiempo o combustible (K).
- **Logística y reparto**: verificar si un mensajero puede completar toda su ruta en zonas con calles de dirección restringida sin exceder su jornada laboral (K).
- **Transporte público**: validar la inspección de redes ferroviarias o de autobuses que combinan vías compartidas bidireccionales (E) y exclusivas unidireccionales (A).
- **Infraestructuras y tuberías**: determinar si un equipo o dron puede revisar conductos unidireccionales (alta presión) y bidireccionales antes de agotar su batería (K).

## 2. Demostración de NP-completitud mediante reducción ($3SAT \le_p MCPP$)
### Gadget de reducción (Papadimitriou, 1976)
Dada una instancia de 3SAT $\langle \phi \rangle$ con $n$ variables $\{x_1, x_2, \dots, x_n\}$ y $m$ cláusulas $\{C_1, C_2, \dots, C_m\}$, donde cada cláusula $C_j = (l_{j1} \lor l_{j2} \lor l_{j3})$:
1. **Construcción de los nodos y aristas de** $G_{MCPP}$:
    - **Nodo base central (**$v$**)**: Vértice origen y retorno para el circuito euleriano del cartero.
    - **Gadgets de Cláusula (**$C_j$**)**: Para cada cláusula $C_j$, se añaden dos nodos $u_j$ y $u_j'$, unidos por 3 arcos dirigidos de coste 1: $(v, u_j)$, $(v, u_j')$ y $(u_j', u_j)$, y un arco dirigido de retorno de coste 0: $(u_j, v)$.
    - **Gadgets de Variable (**$x_i$**) y enlaces de literales**: Cada aparición de un literal de la variable $x_i$ en una cláusula $C_j$ se representa mediante una arista no dirigida de coste 1 que conecta el nodo de la cláusula $u_j$ directamente con el nodo base central $v$ (pasando por el abanico $F(x_i)$).
    - **Orientación del flujo (Asignación de verdad)**:
        - Asignar $x_i = \text{VERDADERO}$ orienta las aristas de sus literales positivos ingresando al nodo de la cláusula ($v \to u_j$**)**, mientras que las de sus literales negativos se orientan saliendo del nodo de la cláusula ($u_j \to v$**)**.
        - Asignar $x_i = \text{FALSO}$ invierte dicha orientación: las aristas de los literales negativos ingresan al nodo de la cláusula ($v \to u_j$**)** y las de los positivos salen hacia la base ($u_j \to v$**)**.
2. **Definición de conjuntos y cotas en MCPP**:
    - **Elementos del grafo mixto**: $E \cup A$, donde $A$ es el conjunto de arcos dirigidos de las cláusulas (de coste 1 y coste 0) y $E$ es el conjunto de aristas no dirigidas de los literales y de conexión a la base (de coste 1).
    - **Cota máxima de costo (**$K$**)**: $$K = \sum_{e \in E \cup A} w(e) = 6m + n$$ Se calcula como la suma del costo de todas las aristas y arcos del grafo mixto considerando que cada uno se recorre exactamente una vez. Para un grafo con $m$ cláusulas (3 arcos de coste 1 por cláusula = $3m$), $3m$ aristas de literales y $n$ aristas de retorno de los abanicos a la base $v$, la cota total es $K = 6m + n$.

### Ejemplo válido
Dada la fórmula $\phi = (x_1 \lor \bar{x}_2 \lor x_3) \land (\bar{x}_1 \lor x_2 \lor x_4)$ con $n=4$ variables y $m=2$ cláusulas.

La construcción del grafo mixto $G_{MCPP}$ se realiza conectando el nodo base $v$, los nodos de cláusula $u_1, u_2$ y los abanicos de las variables:

```mermaid
graph LR 
	v((v)) -->|1| u1((u1)) 
	v -->|1| u1_p((u1')) 
	u1_p -->|1| u1 
	u1 -->|0| v 
	v -->|1| u2((u2)) 
	v -->|1| u2_p((u2')) 
	u2_p -->|1| u2 
	u2 -->|0| v 
	subgraph variables 
		Fx1[F_x1] ---|1, x1| u1 
		Fx1 ---|1, ~x1| u2 
		Fx1 ---|1| v
		Fx2[F_x2] ---|1, ~x2| u1 
		Fx2 ---|1, x2| u2 
		Fx3[F_x3] ---|1, x3| u1 
		Fx4[F_x4] ---|1, x4| u2 
		Fx1 ---|1| v
		Fx2 ---|1| v
		Fx3 ---|1| v
		Fx4 ---|1| v
	end
```

Fijamos la asignación de verdad: $x_1 = 1, x_2 = 1, x_3 = 0, x_4 = 1$. Bajo esta asignación, la orientación de las aristas no dirigidas queda definida así:
- $F_{x_1} \to u_1$ (entra a $u_1$ porque $x_1=1$ es verdadero) y $u_2 \to F_{x_1}$ (sale de $u_2$).
- $F_{x_2} \to u_2$ (entra a $u_2$ porque $x_2=1$ es verdadero) y $u_1 \to F_{x_2}$ (sale de $u_1$).
- $u_1 \to F_{x_3}$ (sale de $u_1$ hacia la variable falsa $x_3$).
- $F_{x_4} \to u_2$ (entra a $u_2$ porque $x_4=1$ es verdadero).

```mermaid
graph LR 
	v((v)) -->|1| u1((u1)) 
	v -->|1| u1_p((u1')) 
	u1_p -->|1| u1 
	u1 -->|0| v 
	v -->|1| u2((u2)) 
	v -->|1| u2_p((u2')) 
	u2_p -->|1| u2 
	u2 -->|0| v 
	subgraph variables 
		Fx1[F_x1] -->|1, x1| u1 
		u2 -->|1, ~x1| Fx1 
		u1 -->|1, ~x2| Fx2[F_x2] 
		Fx2 -->|1, x2| u2 
		u1 -->|1, x3| Fx3[F_x3] 
		Fx4[F_x4] -->|1, x4| u2
		Fx1 ---|1| v
		Fx2 ---|1| v
		Fx3 ---|1| v
		Fx4 ---|1| v
	end
```

Cálculo de la cota $K$:
- $C_1$: 3 arcos dirigidos de coste 1 + 1 arco de coste 0 = **3**.
- $C_2$: 3 arcos dirigidos de coste 1 + 1 arco de coste 0 = **3**.
- Aristas de literales entre cláusulas ($|E_{lit}| = 6$**)**: 6 aristas de coste 1 = **6**.
- Aristas de conexión de los abanicos a la base $v$ **(**$|E_{base}| = 4$**)**: 4 aristas de coste 1 = **4**.
- Cota total $K$: $3 + 3 + 6 + 4 = 16$.

Recorrido en $G_{MCPP}$ (para la asignación $x_1 = 1, x_2 = 1, x_3 = 0, x_4 = 1$):
1. $v \to u_1' \to u_1 \to F_{x_2} \to u_2 \Rightarrow v$ _(Tramo de coste 4: arcos de_ $C_1$_, desvío por_ $x_2$ _y retorno a_ $v$ _por coste 0)_
2. $v \to u_2 \to F_{x_1} \to u_1 \to v$ _(Tramo de coste 3: entrada a_ $C_2$_, desvío por_ $\bar{x}_1$ _y retorno a_ $v$ _por coste 0)_
3. $v \to u_1 \to F_{x_3} \to v$ _(Tramo de coste 3: arco directo_ $v \to u_1$_, desvío por_ $x_3$ _y retorno a_ $v$_)_
4. $v \to u_2' \to u_2 \to v$ _(Tramo de coste 2: arcos internos_ $v \to u_2' \to u_2$ _y retorno a_ $v$ _por coste 0)_
5. $v \to F_{x_4} \to u_2 \to v$ _(Tramo de coste 2: arista_ $v - F_{x_4}$_, arista_ $F_{x_4} \to u_2$ _y retorno a_ $v$ _por coste 0)_
6. $v \to F_{x_1} \to v$, $v \to F_{x_2} \to v$ _(Cierre de aristas no dirigidas restantes de los abanicos, coste 2)_

Número de aristas/arcos atravesados: 16 elementos de coste 1 + 2 arcos de coste 0 = $16 \le K=16$.

### Ejemplo inválido
Si la fórmula $\phi$ contiene una cláusula insatisfacible (donde sus tres literales evalúan a falso bajo cualquier asignación), sus 3 aristas de literales se orientarán saliendo del nodo de cláusula hacia la base ($u_j \to v$), resultando en $\text{in}(u_j) = 0$. Al no recibir flujo de entrada desde las variables, el nodo $u_j$ no podrá hacer uso de su arco gratuito $(u_j \Rightarrow v)$ de coste 0 para equilibrar el circuito. Para cumplir la regla obligatoria de MCPP de recorrer **todas** las aristas de $E \cup A$ y retornar al origen $v$, el cartero se verá obligado a repetir aristas de coste 1, provocando un costo total $> K = 16$, por lo que la respuesta en MCPP es falsa.

### Complejidad temporal de la transformación
Para demostrar que la reducción $3SAT \le_p MCPP$ se realiza en tiempo polinómico determinista, analizamos el tiempo requerido por la función de transformación $f(\phi)$ para construir el grafo mixto $G_{MCPP} = (V, E \cup A)$ a partir de una fórmula $\phi$ con $n$ variables y $m$ cláusulas:
1. **Creación de vértices (**$V$**)**:
    - Se crea 1 nodo base central $v$.
    - Se crean $2m$ nodos para las cláusulas ($u_j, u_j'$).
    - Se crean los nodos correspondientes a los abanicos de las $n$ variables.
    - Complejidad: $O(n + m)$.
2. **Creación de arcos dirigidos (**$A$**)**:
    - Para cada una de las $m$ cláusulas, se generan 4 arcos dirigidos (3 de coste 1 y 1 de coste 0).
    - Complejidad: $O(m)$.
3. **Creación de aristas no dirigidas (**$E$**)**:
    - Para cada cláusula, se leen sus 3 literales y se crean las aristas de enlace hacia los abanicos y el nodo base $v$.
    - Complejidad: $O(m)$.
4. **Cálculo de la cota** $K$ **y función de costes** $w$:
    - Asignar los pesos $w(e) \in \{0, 1\}$ y calcular la suma total de aristas para fijar $K$ requiere una única pasada secuencial sobre los elementos del grafo.
    - Complejidad: $O(|V| + |E \cup A|) = O(n + m)$.

Complejidad total de la reducción: $$O(n + m) = O(|\phi|)$$ La función $f(\phi)$ se ejecuta en **tiempo lineal / polinómico** respecto al tamaño de la fórmula de entrada $\phi$.

## 3. Referencias
- **Papadimitriou, C. H.** (1976). _On the Complexity of Edge Traversing_. Journal of the ACM (JACM), 23(3), 544–554. https://doi.org/10.1145/321958.321974
- **Garey, M. R., & Johnson, D. S.** (1979). _Computers and Intractability: A Guide to the Theory of NP-Completeness_. W. H. Freeman & Co.
- **Sipser, M.** (2013). _Introduction to the Theory of Computation_ (3rd ed.). Cengage Learning.

### Uso de IA Generativa
1. **Herramienta utilizada**: Gemini Notebook 
2. **Propósito del uso**: 
	- Asistencia en la resolución formal y estructuración adaptándolo estrictamente a los apartados de la rúbrica solicitada para el problema MCPP.
3. **Prompts o instrucciones proporcionadas**: 
	- "Explícame el problema MCPP con un ejemplo"
	- "Explícame como funciona el gadget de reducción de 3SAT a MCPP de forma clara y sencilla de entender"
	- "Explica el cálculo de la cota K y el recorrido del cartero paso a paso"
4. **Uso del contenido generado**: 
	- Redacción de la definición del problema en forma de lenguaje de decisión ($MCPP$), junto con sus ejemplos sencillos (válidos/inválidos) y campos de aplicación real.
	- Generación de grafos ilustrativos de las instancias del gadget en Mermaid (válida e inválida).
	- Desarrollo del gadget $3SAT \le_p MCPP$ (basado en la reducción de Papadimitriou, 1976), demostración del comportamiento de los arcos de coste 0, cálculo de la cota $K$ y complejidad polinómica.
5. **Revisión y edición**: 
	- Invento de la IA del funcionamiento del gadget, teniendo que guiarlo y corregirle desde mis prompts leyendo el artículo de Papadimitriou.
	- Corrección de fallos conceptuales del gadget (número de nodos, arcos, pesos de los arcos, dirección de los arcos).