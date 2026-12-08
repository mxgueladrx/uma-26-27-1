# RNN
Procesan una secuencia de datos mediante memoria interna (hidden state), guardando información relevante para que persista a lo largo de los pasos temporales (time steps).

![[Pasted image 20261208191446.png]]

- **Entrada (**$X_t \in \mathbb{R}^{1 \times d}$**)**: representación vectorial de caracteres (o palabras) en el paso temporal $t$. Su tamaño $d$ viene determinado por el tamaño del vocabulario utilizado.
- **Estado oculto (**$H \in \mathbb{R}^{1 \times h}$**)**: estado actual de las unidades ocultas (hidden units). El número de unidades ocultas $h$ es un hiperparámetro a determinar.
- **Salida (**$O \in \mathbb{R}^{1 \times d}$**)**: su dimensión depende de la tarea, pero para predicción/generación de texto tiene el mismo tamaño que la entrada ($d$).

Las matrices de pesos son compartidas en todos los time steps:
- $W_{xh} \in \mathbb{R}^{d \times h}$: de entrada a unidades ocultas.
- $W_{hh} \in \mathbb{R}^{h \times h}$: de unidades ocultas a unidades ocultas.
- $W_{ho} \in \mathbb{R}^{h \times d}$: de capa oculta a salida.

---

Paso de forward para el time step $t$: 
- **Capa oculta**: usa $\tanh$ con salida $[-1,1]$. La sigmoide $\sigma$ sufre desvanecimiento del gradiente. $$\tanh(x)=\frac{e^x - e^{-x}}{e^x+e^{-x}} \\\\ \sigma(x)=\frac{1}{1+e^{-x}} \\\\ H_t=\phi(X_tW_{xh}+H_{t-1}W_{hh}+b_h)$$
- Capa de salida: usa lineal o softmax, convirtiendo la salida a una distribución de probabilidad multiclase que suman 1 (se escoge la clase de mayor probabilidad). $$ \sigma(z)_i=\frac{e^{z_i}}{\sum_{j=1}^K e^{z_j}} \\\\ O_t = H_tW_{ho} + b_o$$

---

Se introduce un token en cada time step. Las matrices de pesos se repiten y comparten entre todos los time steps, aplicando backpropagation through time (BPTT). La longitud de secuencia es importante:
- **Si es larga**: provoca inestabilidad en el entrenamiento y falla al aprender nueva información.
- **Si es corta**: limita la compresión contextual solo a entradas inmediatas.

**BPTT**: se aplica la regla de la cadena retropropagando los gradientes por la red desplegada, y el gradiente respecto a cada parámetro debe sumarse en todas las posiciones donde aparece.

Sea $w_h$ englobando $W_{xh}$ y $W_{hh}$, $f$ la función de transformación de la capa oculta y $g$ la de salida: $$h_t = f(x_t, h_{t-1}, w_h) \\\\ o_t = g(h_t, w_o)$$
La función de pérdida $L$ a lo largo de $T$ times steps: $$L(x_1,\dots,x_T,y_1,\dots,y_T,w_h,w_o)=\frac{1}{T} \sum^{T}_{t=1}l(y_t, o_t)$$
En secuencias largas, la parte de retropropagación puede provocar desvanecimiento o explosión de gradientes. Para evitarlo se usa truncamientos o gradient clipping.

---

**Truncamiento BPTT**: evita desvanecimiento del gradiente y coste computacional. Divide la entrada en segmentos cortos (16-128 time steps), realiza retropropagación en cada segmento y desconecta el estado oculto antes del siguiente segmento.

**Gradient clipping**: evita explosión del gradiente. Heurística que limita la magnitud de los gradientes proyectándolos sobre una bola de radio $\theta$ siempre que su norma supere dicho umbral $$g =\min (1, \frac{\theta}{\|g\|})g$$
Garantiza que $\|g\| \le \theta$, mantiene el gradiente actualizado alineado con la dirección original de $g$.

---

Métodos de inicialización de pesos:
- **Small Random Values (gaussian or uniform)**: pesos en rango pequeño (ej. $[-0.1, 0.1)$). Rompe la simetría entre neuronas y evita la saturación inmediata de $\tanh$, pero no es eficiente para dependencias temporales profundas.
- **Xavier/Glorot Initialization**: escala los pesos aleatorios según el número de unidades de entrada y salida de la capa para mantener varianza constante. Mitiga vanishing/exploding gradients en redes menos profundas y es adecuada para activaciones simétricas ($\tanh$ y sigmoide).
- **Orthogonal Initialization**: inicializa los pesos (especialmente la matriz de pesos recurrentes) como matrices ortogonales aleatorias, lo que preserva la norma de los gradientes durante BPTT. Evita el problema de gradientes en RNNs y facilita aprender dependencias a largo plazo.

**Robustness (Robustez)**: capacidad del modelo para mantener un rendimiento estable y preciso ante ligeros cambios en la entrada. Se busca en despliegue.

**Smoothness (Suavidad)**: pequeños cambios en la entrada producen solo cambios pequeños y proporcionales en la salida, sin saltos abruptos en las fronteras de decisión. Se busca en entrenamiento.