# 4. Embeddings y Arquitectura Seq2Seq con Atención

## Parte I: Embeddings y GloVe

### Embeddings
* **Concepto y motivación**: a diferencia de *one-hot encoding* y TF-IDF (que no capturan significado), un *embedding* es una **representación vectorial densa** aprendida de los datos donde palabras con significados similares quedan próximas en el espacio vectorial.
* **Word2Vec y GloVe**: aprenden *embeddings* a partir de grandes corpus explotando patrones de coocurrencia de palabras. Palabras semánticamente relacionadas terminan con vectores próximos porque aparecen en contextos similares y comparten patrones de coocurrencia semejantes.

### GloVe (*Global Vectors for Word Representation*)
* **Funcionamiento**: modelo **no supervisado** basado en conteos que analiza **estadísticas globales** de todo el corpus, partiendo de la idea de que las **razones de las probabilidades de coocurrencia** capturan información semántica.
* **Matriz de coocurrencia**: matriz grande y dispersa (vocabulario × vocabulario) que registra cuántas veces aparece cada palabra en el contexto de otra dentro de una **ventana de contexto**.
	- *Efecto del tamaño de ventana*: **aumentar la ventana** incorpora relaciones entre palabras más alejadas, favoreciendo asociaciones semánticas más globales.
* **Vectores y sesgos**: cada palabra tiene inicialmente un *word vector* y un *context vector* cuyo producto escalar aproxima el logaritmo de los conteos de coocurrencia. Los sesgos (*biases*) se descartan tras entrenar y el *embedding* final combina ambos vectores.
* **Función de ponderación**: reduce el peso de las coocurrencias muy frecuentes (saturándose en un límite para que no dominen) y evita que las extremadamente raras dominen el entrenamiento.

### Medidas de similitud
* **Cosine Similarity**: mide el **ángulo** (dirección) entre dos vectores, ignorando su magnitud.
	- Ventajas*: estándar para similitud semántica de palabras/oraciones; ideal para comparar *embeddings* de distinta longitud en espacios de alta dimensión.
	- *Limitaciones*: ignora diferencias de magnitud útiles y puede fallar con vectores cercanos a cero.
* **Dot Product**: mide alineación **incluyendo la magnitud** (vectores largos y alineados dan valores mayores).
	- *Ventajas*: rápido y simple; útil dentro de modelos neuronales (ej. atención) o cuando la magnitud importa.
	- *Limitaciones*: no es invariante a la escala (vectores grandes parecen artificialmente más similares), por lo que no es ideal para similitud semántica sin normalización.

---

## Parte II: Arquitectura Seq2Seq con Atención

### Arquitectura Seq2Seq básica y *Bottleneck*
* **Estructura *Encoder–Decoder***: mapea secuencias de entrada y salida de **longitudes diferentes y variables**.
	- **Encoder**: procesa toda la secuencia de entrada y la comprime en un **único vector de tamaño fijo**.
	- **Decoder**: toma ese vector y genera la salida token a token hasta emitir el token de fin de secuencia.
	- **Celdas recurrentes**: puede usar Vanilla RNN, **GRU** (más simple, un único estado oculto) o **LSTM** (usa su *hidden state* para calcular la atención).
* **Tokens especiales**:
	- **`<EOS>`**: marca el fin de la entrada en el *encoder* (y el fin de generación en el *decoder*).
	- **`<BOS>` / `<START>`**: primer token de entrada al *decoder* para iniciar la generación.
	* **`<PAD>`**: rellena secuencias cortas en un *batch* para igualar longitudes.
	* **`<UNK>`**: representa palabras fuera del vocabulario.
* **Problema del cuello de botella (*Bottleneck*)**: comprimir toda la entrada en un único vector fijo hace que, en oraciones largas o complejas, se pierdan detalles relevantes y se degrade la salida.

### Mecanismo de Atención
* **Qué resuelve**: permite al *decoder* mirar directamente todos los estados ocultos del *encoder* en cada paso en lugar de depender de un solo vector resumen.
	-  **Ventajas**: soluciona el *bottleneck*, mantiene el rendimiento en oraciones más largas que las vistas en entrenamiento, mitiga el *vanishing gradient* (crea atajos hacia estados lejanos) y aporta **interpretabilidad** (el alineamiento entre palabras de entrada y salida se aprende solo).
* **Flujo paso a paso (Atención de Bahdanau)**:
	  1. Compara el estado oculto actual del *decoder* con todos los estados ocultos del *encoder* para obtener **puntuaciones de alineamiento** (dimensionadas según el hiperparámetro **dimensión de atención $A$**).
	  2. Aplica **softmax** para obtener los **pesos de atención** (suman 1).
	  3. Calcula el **vector de contexto** como la **suma ponderada** de los estados ocultos del *encoder*. **Su dimensión es $H$** (la misma que la de los estados del *encoder*).
	  4. Concatena el vector de contexto con la entrada del *decoder* para actualizar su estado oculto y generar la predicción mediante softmax.

### Bahdanau vs. Luong
| Característica | Bahdanau (Aditiva) | Luong (Multiplicativa / *Dot-product*) |
| :--- | :--- | :--- |
| **Cálculo de puntuación** | Combina estados mediante suma y función $\tanh$ | Producto escalar (*dot-product*) o con matriz aprendida |
| **Eficiencia y rendimiento** | Más lenta | **Más rápida** (multiplicación matricial) y suele mejorar el BLEU |
| **Parámetros** | Siempre tiene matrices y vector aprendibles | La variante *dot-product* básica no tiene parámetros extra (exige misma dimensión en *encoder* y *decoder*); la multiplicativa aprende una matriz |

### Entrenamiento, Parámetros y Evaluación
* **Teacher Forcing**: durante el entrenamiento, alimenta al *decoder* con el **token objetivo real** en lugar de su propia predicción anterior.
	-  *Ventajas*: acelera el entrenamiento, estabiliza gradientes, ayuda en secuencias largas y evita acumulación de errores al entrenar.
	* *Desventajas*: el modelo no aprende a recuperarse de sus propios errores y crea una brecha entre entrenamiento e inferencia.
	* *Solución*: reducir gradualmente la probabilidad de *teacher forcing* durante el entrenamiento.
* **Parámetros y longitud de secuencia ($T$)**: la **capa de salida** concentra la gran mayoría de los parámetros del modelo (seguida de *decoder*, *encoder* y atención). Variar la longitud de secuencia $T$ **no cambia el número de parámetros**, pero sí aumenta el tiempo de ejecución y el consumo de memoria.
* **Métrica BLEU**: evalúa la calidad de traducción comparando la salida del modelo con **referencias humanas** mediante dos componentes:
	  1. **Precisión de n-gramas** (solapamiento de 1 a 4 palabras consecutivas).
	  2. **Penalización por longitud (*length penalty*)** para evitar que el modelo haga trampa generando frases muy cortas.