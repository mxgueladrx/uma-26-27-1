# Seq2Seq
**Embedding**: es una representación vectorial densa de una palabra aprendida a partir de datos, donde palabras con significados similares tienden a tener representaciones vectoriales similares y se sitúan cerca en el espacio vectorial.

---

**GloVe**: algoritmo de aprendizaje no supervisado basado en conteos donde las razones de las probabilidades de co-ocurrencia contienen información semántica valiosa, capturada analizando estadísticas globales sobre todo un corpus.

**Matriz de co-ocurrencia**: para un vocabulario de tamaño $V$, construye una matriz $X \in \mathbb{R}^{V \times V}$, donde cada entrada $X_{ij}$ registra cuántas veces aparece la palabra $j$ en el contexto de la palabra $i$ dentro de una ventana de contexto predefinida.

Cada palabra $i$ se representa por un word vector ($w_i$) y un context vector ($\tilde{w}_i$). GloVe aprende vectores cuyo producto escalar aproxima el logaritmo de los conteos ($w_i^T \tilde{w}_j + b_i + \tilde{b}_j \approx \log X_{ij}$) minimizando la función de pérdida $J$: $$J = \sum_{i,j=1}^V f(X_{ij})(w_i^T \tilde{w}_j + b_i + \tilde{b}_j - \log(X_{ij}))^2$$
**Función de peso** $f(x)$: reduce el peso de las palabras muy frecuentes: $$f(x) = \begin{cases} (\frac{x}{x_{\max}})^\alpha, & x < x_{\max} \\ 1, & x \ge x_{\max} \end{cases}$$
El vector final es $final\_embedding(i)=w_i + \tilde{w}_i$.

---

**Medidas de similitud**: 
- **Cosine Similarity**: mide el ángulo entre dos vectores (similitud de dirección independientemente de su magnitud). $$cosine(u, v) = \frac{u · v}{\|u\|·\|v\|}$$
- **Dot product**: mide cuánto apuntan dos vectores en la misma dirección, incluyendo la magnitud. $$u · v = \sum_{i=1}^n u_i v_i$$
---

**BLEU (Bilingual Evaluation Understudy)**: métrica que evalúa la calidad de texto generado comparando la salida del modelo con una o más traducciones de referencia humanas. Mide:
- **Precisión de n-gramas**: cuantas palabras o secuencias de palabras de la salida aparecen en la referencia.
- **Penalización por longitud**: evita que el modelo haga trampa generando oraciones muy cortas.

---

**Vector de contexto**: snapshot de las palabras fuente y su contexto más relevante para la palabra que se está traduciendo en ese instante.

**Atención de Bahdanau**: en cada paso del decoder, compara el estado oculta actual del decoder con todos los del encoder para producir attention weights, construye un context vector como suma ponderada de los estados del encoder y lo introduce al decoder con sus entradas habituales.

Para cada paso de tiempo $t$ del decoder:
- **Allignment scores**: usa el estado oculto del decoder para calcular los scores de alineamiento $e_{t,k}$ con cada estado oculto del encoder $h_k$: $$e_{t,k} = a(s_{t-1}, h_k) = v_a^\top \tanh(W_s s_{t-1} + W_h h_k)$$
- **Attention weights**: softmax a los scores: $$\alpha_{t,k} = \frac{\exp(e_{t,k})}{\sum_{i=1}^m \exp(e_{t,i})}, \quad k = 1, \dots, m$$
- **Context vector**: suma ponderada de los estados del encoder: $$c_t = \sum_{k=1}^m \alpha_{t,k} h_k$$
- **Actualización y emisión**: combina $c_t$ con las entradas del decoder y el estado oculto previo para producir el nuevo estado oculto $s_t$ y la palabra de salida $\hat{y}_t$.

---

**Seq2Seq**: mapea una secuencia de entrada a una de salida con longitudes diferentes y variables mediante:
- **Encoder**: procesa la secuencia de entrada y lo comprime en un vector de tamaño fijo.
- **Decoder**: toma ese vector y genera la secuencia de salida hasta producir un token de fin de secuencia.

Sin atención hay un cuello de botella ya que grandes entradas no se puede retener tantos detalles a un vector fijo.

**RNN para Seq2Seq**: se puede usar cualquier modelo con estado interno (RNN, GRU o LSTM). GRU es más simple (tiene un único estado oculto). En LSTM, se usa la celda de estado oculto para calcular la atención.

**Tokens Especiales**:
- **EOS (End of Sequence)**: se introduce al final de la secuencia fuente en el encoder para señalar el fin de la secuencia fuente y finalizar sus estados ocultos.
- **BOS (Beginning of Sequence)**: el decoder recibe este token como primer input para generar la secuencia objetivo.
- **PAD (Padding)**: rellena secuencias en un batch para que todas tengan la misma longitud.
- **UNK (Unknown token)**: representa palabras o tokens que no están en el vocabulario del modelo.

---

**Teacher forcing**: usa el token target real como entrada al decoder en cada paso durante el entrenamiento (en lugar de la predicción anterior). El modelo aprende secuencias más largas y evita la acumulación de errores. No se recupera de los errores crea una brecha entre train/test. Se usa gradualmente (90% al principio y 10% al final) y que corrija sus errores.

---

**Loss y retropropagación**: se calcula la loss comparando los tokens predichos con la secuencia target y el error se retropropaga para actualizar los parámetros entrenables: pesos y sesgos de la GRU, parámetros de alineamiento de Bahdanau, capa de proyección de salida y token embeddings.

![[Pasted image 20261209212209.png]]

---

**Atención de Luong (Multiplicative Attention)**: mecanismo más simple y rápido que Bahdanau que mejora típicamente los scores BLEU sobre Bahdanau en benchmarks:
- **Basic dot-product attention**: $e_i = s^T h_i \in \mathbb{R}$.
- **Multiplicative attention**: $e_i = s^T W h_i \in \mathbb{R}$ ($W$ se aprende).

![[Pasted image 20261209212542.png]]