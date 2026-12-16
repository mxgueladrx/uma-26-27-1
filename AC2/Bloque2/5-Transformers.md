# 5. Transformers y el Modelo BERT

## 1. Arquitectura Transformer (*Attention Is All You Need*)
* **Salto frente a Seq2Seq**: elimina por completo la recurrencia y las convoluciones. Procesa todos los tokens **simultáneamente** mediante *self-attention* y capas *feed-forward*, permitiendo **procesamiento paralelo** durante el entrenamiento.
* **Encoder** (bloques apilados con *Input Embedding + Positional Encoding*):
	  1. **Encoder Self-Attention (*Multi-Head*)**: todos los tokens se miran entre sí; $Q$, $K$ y $V$ salen de los estados del *encoder*.
	  2. **Feed-Forward Network (FFN)**: procesa la información recogida de forma independiente en cada posición.
	  3. **Add & Norm** tras cada subcapa.
* **Decoder** (bloques apilados con *Output Embedding + Positional Encoding*):
	  1. **Masked Self-Attention**: cada token mira únicamente a los **tokens anteriores** (unidireccional); $Q$, $K$ y $V$ salen del *decoder*.
	  2. **Decoder-Encoder Attention**: el token objetivo consulta la secuencia fuente; las **Queries ($Q$)** vienen del *decoder*, y las **Keys ($K$) y Values ($V$)** vienen del *encoder*.
	  3. **FFN** y **Add & Norm** tras cada subcapa, terminando en una capa **Linear + Softmax** para obtener probabilidades.

## 2. Mecanismos internos clave
* **Self-Attention ($Q, K, V$)**: relaciona cada palabra con todas las demás para desambiguar su significado según el contexto. Cada token se proyecta mediante matrices aprendidas en:
	-  **Query ($Q$)**: lo que el token busca.
	* **Key ($K$)**: resumen de cada token para evaluar su relevancia respecto a la *Query*.
	* **Value ($V$)**: contenido real que se recupera.
	 * *Proceso*: se compara $Q$ con $K$ (producto escalar escalado), se aplica **softmax** para obtener pesos de atención y se hace una suma ponderada de los $V$ para generar el nuevo *embedding* contextual.
* **Multi-Head Attention**: usa varias cabezas en paralelo para capturar distintos matices semánticos (como múltiples filtros globales).
	* Todas las cabezas ven la misma entrada, pero **cada cabeza tiene sus propias matrices $Q, K, V$** (no comparten pesos).
	* La salida final se obtiene **concatenando** las salidas de todas las cabezas y aplicando una proyección lineal ($W_O$), **no** sumando sus matrices de puntuación.
* **Add & Norm**:
	* **Conexión residual (*Add*)**: suma la entrada de la subcapa a su salida para aprender una corrección y facilitar el apilamiento profundo; **no tiene parámetros entrenables**.
	* **Layer Normalization (*Norm*)**: normaliza a lo largo de la dimensión oculta (con parámetros aprendidos de escala y desplazamiento) para estabilizar el entrenamiento y el flujo del gradiente.
* **Feed-Forward Network (FFN)**: dos capas lineales con activación **ReLU** (expande la dimensión y la vuelve a contraer) aplicadas por igual a cada token. Es el componente que **concentra la mayor parte de los parámetros** del modelo.

## 3. El modelo BERT (*Encoder-Only*)
* **Diferencia principal**: BERT utiliza **solo bloques de Encoder** (sin *decoder* generativo) y aplica **atención bidireccional** en todas sus capas, incorporando contexto izquierdo y derecho simultáneamente (a diferencia de los modelos autorregresivos tradicionales, que son unidireccionales).
* **Construcción de la entrada**: la representación inicial de cada token se forma **sumando** (elemento a elemento) tres *embeddings*:
	* **Token Embedding + Segment Embedding** (Oración A o B) **+ Position Embedding**.
* **Tokens especiales**: **`[CLS]`** al inicio de la secuencia y **`[SEP]`** entre oraciones y al final.
* **Tareas de comprensión** (sin generación de texto):
	* **Extractive QA**: extrae el fragmento de respuesta dentro de un contexto dado.
	* **Sentence Similarity**: compara representaciones de oraciones usando *cosine similarity*.
	* **NER (*Named Entity Recognition*)**: asigna una etiqueta de categoría (persona, lugar, etc.) a cada token.

## 4. Entrenamiento de BERT (2 fases)

### Fase 1: Preentrenamiento (*Pre-training*)
Se entrena sobre grandes corpus no etiquetados con pares de oraciones `[CLS] A [SEP] B [SEP]`, optimizando la suma de dos pérdidas (con Adam/AdamW, *warmup + decay* y definido por **steps** en lugar de *epochs*):
* **MLM (*Masked Language Modeling*)**: selecciona un subconjunto aleatorio de tokens para predecir los originales usando contexto bidireccional (pérdida *cross-entropy*). Los tokens seleccionados pueden sustituirse por **`[MASK]`**, por **otro token aleatorio** o **mantenerse sin cambios**, aunque el modelo **siempre predice el token original**.
* **NSP (*Next Sentence Prediction*)**: clasifica mediante la salida de **`[CLS]`** (pérdida *binary cross-entropy*) si la oración B sigue realmente a la A (*IsNext*) o es aleatoria (*NotNext*), aprendiendo coherencia entre oraciones.

### Fase 2: Ajuste fino (*Fine-tuning*)
Se añade una pequeña **cabeza específica (*task head*)** sobre el modelo preentrenado y se entrena *end-to-end* con datos etiquetados:
* **Clasificación**: capa lineal sobre **`[CLS]`**.
* **NER**: clasificador sobre la representación de cada token.
* **Extractive QA**: clasificadores de inicio y fin (*start/end*) sobre los tokens.
* **Hiperparámetros frente al preentrenamiento**: *batch size* más pequeño, *learning rate* más bajo (AdamW) y pocas *epochs* (usando *early stopping* para evitar *overfitting*).