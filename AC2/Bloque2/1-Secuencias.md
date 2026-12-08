# Secuencias
Para convertir texto a vectores de entrada:
- Cargar el texto en memoria como strings.
- Dividir las cadenas en tokens (palabras o caracteres).
- Construir un diccionario para asociar cada elemento del vocabulario con un índice numérico.
- Convertir el texto en secuencias de índices numéricos.

**Tokenización**: los tokens son unidades atómicas indivisibles del texto (caracteres, palabras o subpalabras).

**Corpus**: colección de textos sobre los cuales se usan para entrenar.

**Vocabulario**: objeto que asocia cada valor de token con un índice numérico único. Se determina el conjunto de tokens únicos en el corpus de entrenamiento y se asigna un índice numérico a cada uno. El token `<unk>` se usa para tokens no vistos anteriormente.

---

**Ley de Zipf**: establece que la frecuencia $n_i$ de la $i$-ésima palabra más frecuente sigue una línea recta en escala $\log$-$\log$. $$n_i \propto \frac{1}{i^\alpha} \\\\ \log n_i = -\alpha \log i + c$$![[Pasted image 20261208184204.png]]

**N-gramas**: combinación de tokens sucesivos. Las frecuencias de bigramas y trigramas se comportan de la misma manera (siguel la ley de Zipf) que las de unigramas.
- **Unigramas**: palabras individuales.
- **Bigramas**: dos palabras consecutivas.
- **Trigramas**: tres palabras consecutivas.

![[Pasted image 20261208184412.png]]

---

**Perplejidad**: métrica para evaluar/comparar LLMs. Mide la incertidumbre sel modelo respecto a las posibles elecciones para predecir el siguiente token en una frase. Equivale al número de opciones que tiene el modelo para la siguiente palabra.

Rango de 1 (mejor caso, estima el token objetivo con probabilidad 1) al número de tokens únicos en el vocabulario (ej. si la perplejidad es 10, cada token tiene una probabilidad de 1/10). 

Probabilidad de una frase: $$P(W) = P(w_1, w_2,\dots,w_n)=\prod_{t=1}^nP(w_t\mid w_{t-1},\dots,w_1)$$
Probabilidad normalizada:  $$ P_{\text{norm}}(W)=P(W)^{1/n}$$
Perplejidad: $$PP(W) = \frac{1}{P_{\text{norm}}(W)} = \sqrt[n]{\frac{1}{P(w_1, w_2, \dots, w_n)}}$$

---

**Representación de texto**: 

![[Pasted image 20261208185948.png]]

**One-Hot encoding**: cada token se representa mediante un vector cuya longitud es igual al tamaño del vocabulario, donde todas las entradas son 0 excepto la posición correspondiente al índice del token, que vale 1.

**Bag of Words**: vector de longitud igual al tamaño del vocabulario que cuenta cuántas veces aparece cada token en el texto. No se usa en RNNs ya que descarta el orden de los elementos.

**TF-IDF (Term Frequency - Inverse Document Frequency)**: resalta las palabras más representativas y discriminativas del contenido de un documento (mayor TF-IDF). Es simple, rápido, eficiente y no requiere entrenamiento con datos etiquetados. Tiene una falta de comprensión semántica.
$$\text{TF}(t, d) = \frac{\text{Número de veces que el término } t \text{ aparece en el documento } d}{\text{Número total de palabras en el documento } d} \\\\ \text{IDF}(t, D) = \log\left(\frac{\text{Número total de documentos en } D}{\text{Número de documentos que contienen } t}\right) \\\\ \text{TF-IDF}(t, d, D) = \text{TF}(t, d) \times \text{IDF}(t, D)$$

**Embeddings**: mapeo de datos a un espacio vectorial para capturar semántica y relaciones. Los elementos con significados similares tienden a estar más cerca en el espacio vectorial, y permite capturar direcciones semánticas mediante aritmética vectorial (ej. king - man + woman $\approx$ queen).