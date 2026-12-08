# LSTM
Introduce la celda de memoria (memory cell) que reemplaza a los nodos tradicionales en la capa oculta de la red. La información fluye a través de dos estados:
- **Cell State** ($C_t$): representa la memoria a largo plazo. Se actualiza mediante operaciones elemento a elemento evitando el desvanecimiento del gradiente y permitiendo la retención de memoria a largo plazo.
- **Hidden State** ($H_t$ o $h_t$): representa la memoria a corto plazo, conteniendo información sobre la secuencia procesada hasta ese instante.

La entrada $X_t$ y el estado anterior $H_{t-1}$ interactúan con el cell state a través de tres puertas y un nodo de entrada/celda candidata.

**Forget Gate** ($F_t$): determina que información del cell state anterior $C_{t-1}$ debe guardarse y cuál descartarse (filtro sobre la memoria a largo plazo). Toma $X_t$ y $H_{t-1}$ y los pasa por una sigmoide $\sigma$, produciendo un vector $F_t$ con valores 0 (descartar) y 1 (guardar): $$F_t=\sigma(X_tW_{xf}+H_{t-1}W_{hf}+bf)$$
**Input Gate** ($I_t$) **y Candidate Cell State** ($\tilde{C}_t$): decide que nueva información debe añadirse al cell state y almacenarse en la celda de memoria.
- **Decisión de actualización** ($I_t$): una sigmoide determina que partes del vector se añaden al cell state. $$I_t = \sigma(X_tW_{xi}+H_{t-1}W_{hi}+b_i)$$
- **Estado de la celda candidato** ($\tilde{C}_t$): una $\tanh$ genera un vector candidato con las posibles actualizaciones para el cell state. $$\tilde{C}_t=\tanh(X_tW_{xc}+H_{t-1}W_{hc}+b_c)$$
**Actualización del cell state** ($C_t$): mediante multiplicación elemento a elemento $\odot$: $$C_t=F_t\odot C_{t-1}+I_t\odot \tilde{C}_t$$
**Output gate** ($O_t$) **y hidden state** ($H_t$): determina el $H_t$ para el time step actual, filtrando cell state actualizado antes de la salida.
- **Filtrado del cell state** ($O_t$): una sigmoide decide que partes del cell state contribuirán al hidden state. $$O_t=\sigma(X_tW_{xo}+H_{t-1}W_{ho}+b_o)$$
- **Cálculo del hidden state** ($H_t$): se pasa el cell state por una $\tanh$ y se multiplica elemento a elemento por $O_t$: $$H_t=O_t \odot \tanh(C_t)$$

---

Una celda LSTM aprende 8 matrices de pesos (4 para $X_t$ y 4 para $H_{t-1}$) y 4 vectores de sesgo. Sea $i$ la dimensión de entrada y $h$ el número de hidden units: $$\text{total\_parameters}=4h(h+i+1)$$El entrenamiento se hace con BPTT. Evita el desvanecimiento del gradiente, pero no garantiza que no exista. Proporciona una forma más sencilla de aprender dependencias a larga distancia.

- **Multi-stack LSTM (Deep LSTMs)**: varias capas LSTM apiladas verticalmente donde la salida de una capa alimenta a la siguiente.
- **Bidirectional LSTMs**: combinan una forward layer y una backward layer para tareas donde es crucial acceder tanto al contexto pasado como al futuro.

---

GRU (Gated Recurrent Unit): simplificación de la LSTM que fusiona el cell state y el hidden state en un único hidden state ($h_t$). Usa dos puertas en vez de tres y un estado oculto candidato de hidden state ($\tilde{h}_t$):
- **Update Gate** ($z_t$): cuánta información pasada se debe guardar frente a cuál reemplazar. Actúa como coeficientes de interpolación entre $h_{t-1}$ y $\tilde{h}_t$: valores grandes de $z_t$ favorecen incorporar nueva información, valores pequeños favorecen preservar la memoria existente. $$z_t=\sigma(W_{XZ}x_t+W_{HZ}h_{t-1}+b_z)$$
- **Reset Gate** ($r_t$): cuánta información del estado anterior debe olvidarse o considerarse al calcular la nueva memoria. $r_t \odot h_{t-1}$ actúa como puerta sobre el estado oculto anterior antes de contribuir al estado candidato. $$r_t = \sigma(W_{XR} x_t + W_{HR} h_{t-1} + b_R)$$
- **Candidate Hidden State** ($\tilde{h}_t$): $$\tilde{h}_t = \tanh(W_{XH} x_t + W_{HH}(r_t \odot h_{t-1}) + b_H)$$
- **Hidden State** ($h_t$): $$h_t = (1 - z_t) \odot h_{t-1} + z_t \odot \tilde{h}_t$$
Tiene 3 matrices de entrada + 3 recurrentes (25% menos de parámetros).

![[Pasted image 20261208204108.png]]

Elegir LSTM cuando las dependencias sean largas y haya muchos datos y recursos. GRU es más ligero y rápido, se usa con datasets pequeños y recursos limitados.