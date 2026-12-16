# 1. Conversión de Texto en Datos de Secuencia

## Pipeline de preprocesamiento
1. Cargar el texto en memoria como cadenas (*strings*).
2. Dividir el texto en **tokens**.
3. Construir un **vocabulario** que asocie cada token único a un índice numérico.
4. Convertir el texto en secuencias de índices numéricos.

## Tokenización
* **Token**: unidad básica e indivisible de texto cuya granularidad depende del método de tokenización elegido (caracteres, palabras o subpalabras).
* **Basada en palabras (*Word-Based*)**:
	* *Ventajas*: secuencias cortas y conserva el significado semántico.
	* *Limitaciones*: vocabulario muy grande y problema grave con palabras fuera de vocabulario (**OOV**).
* **Basada en caracteres (*Character-Based*)**:
	- *Ventajas*: vocabulario muy pequeño y **sin problemas de OOV** (cualquier palabra se descompone en caracteres conocidos).
	-  *Limitaciones*: secuencias muy largas (mayor coste computacional) y cada carácter aporta poco significado.
* **Basada en subpalabras (*Subword-Based*, ej. BPE)**:
	* *Ventajas*: **equilibrio** entre tamaño de vocabulario y longitud de secuencia; maneja bien palabras OOV descomponiéndolas en subpalabras conocidas y conserva información morfológica.
	  - *Funcionamiento de BPE*: parte de caracteres individuales y fusiona iterativamente los pares adyacentes más frecuentes hasta alcanzar el tamaño de vocabulario deseado.

## Corpus, Vocabulario y Estadísticas del Lenguaje
* **Corpus**: colección de textos sobre los que se entrena el modelo.
* **Vocabulario**: diccionario que asigna un índice único a cada token del corpus. Los tokens desconocidos (OOV) se sustituyen por el token especial **`<unk>`**.
* **Ley de Zipf**: la frecuencia de las palabras sigue una línea recta en escala log-log (salvo las primeras palabras más frecuentes), es decir, pocas palabras aparecen muchísimo y la mayoría muy poco.
* **N-gramas**: combinaciones de tokens consecutivos (**unigramas** = 1, **bigramas** = 2, **trigramas** = 3); sus frecuencias también siguen la Ley de Zipf.

## Evolución de las Representaciones de Texto
* **One-Hot Encoding**: vector de longitud igual al vocabulario con un `1` en el índice del token y `0` en el resto. Solo identifica el token, **no captura semántica**.
* **Bag-of-Words (BoW)**: vector que cuenta cuántas veces aparece cada token. **Descarta completamente el orden** de las palabras, por lo que **no se usa como entrada directa en RNNs**.
* **TF-IDF**: resalta las palabras más **representativas y discriminativas** de un documento dentro de una colección (penaliza términos muy frecuentes en todos los documentos). Es rápido y no requiere datos etiquetados, pero **carece de comprensión semántica**.
* **Embeddings**: mapean tokens a un espacio vectorial denso donde palabras con significado similar aparecen próximas.
	-  *Estáticos* (Word2Vec, GloVe): un único vector fijo por palabra.
	* *Contextuales* (BERT, GPT): el vector cambia según el contexto de la frase.

## Evaluación: Perplejidad (*Perplexity*)
* **Qué mide**: la **incertidumbre** o "sorpresa" del modelo al predecir el siguiente token; intuitivamente equivale al número efectivo de opciones igualmente probables entre las que duda.
* **Interpretación**: **menor perplejidad es mejor** (indica mayor confianza en la predicción).
* **Valores límite**:
	- **Mínimo = 1**: certeza total (el modelo predice el token correcto con probabilidad 1).
	* **Máximo (*baseline* aleatorio) = tamaño del vocabulario**: cuando el modelo asigna la misma probabilidad uniforme a todos los tokens.
* **Limitación moderna**: en LLMs actuales, una baja perplejidad es necesaria pero insuficiente por sí sola (se complementa con pruebas de razonamiento, código o factualidad).