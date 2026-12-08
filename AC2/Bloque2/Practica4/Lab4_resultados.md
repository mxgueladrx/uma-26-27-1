# Práctica 4 - Resultados de embeddings y Seq2Seq

# Parte I - Embeddings GloVe: similitud semántica

**Objetivo:** analizar la información semántica de GloVe 6B con 50, 100 y 300 dimensiones, comparando pares de palabras relacionadas y no relacionadas mediante similitud coseno y producto escalar.

## Configuración

- GloVe 6B (`glove.6B.{50,100,300}d.txt`), 400.000 palabras en cada tamaño.
- 13 pares relacionados y 10 pares no relacionados.
- Similitud coseno: `u · v / (||u|| ||v||)`.
- Producto escalar: `u · v` (sin normalizar).

## Resultados medios

| Dimensión | Tipo | Coseno medio | Producto escalar medio | Norma media |
|---|---|---:|---:|---:|
| 50d | Relacionados | 0.762 | 20.75 | 5.20 |
| 50d | No relacionados | 0.177 | 4.65 | 5.20 |
| 100d | Relacionados | 0.719 | 24.20 | 5.76 |
| 100d | No relacionados | 0.155 | 4.88 | 5.76 |
| 300d | Relacionados | 0.598 | 25.37 | 6.58 |
| 300d | No relacionados | 0.067 | 2.71 | 6.58 |

El coseno mantiene una separación clara entre ambos grupos en las tres dimensiones. El producto escalar también ordena bien dentro de cada dimensión, pero su escala crece con la norma, así que no debe compararse entre 50d, 100d y 300d.

### Coseno medio por dimensión

![Coseno medio](figuras/glove_coseno_medio.png)

La similitud de los pares relacionados baja al aumentar la dimensión (0.76 → 0.72 → 0.60), y la de los no relacionados también baja (0.18 → 0.15 → 0.07). El margen entre ambos grupos se mantiene amplio en los tres casos.

### Producto escalar medio por dimensión

![Producto escalar medio](figuras/glove_dot_medio.png)

El producto escalar de los pares relacionados crece con la dimensión (20.8 → 24.2 → 25.4), pero el de los no relacionados no sigue la misma tendencia (4.7 → 4.9 → 2.7). La escala absoluta no es comparable entre tamaños.

### Norma media de los vectores

![Norma media](figuras/glove_normas.png)

La norma media crece con la dimensión (5.20 → 5.76 → 6.58). Esto explica por qué el producto escalar aumenta con la dimensión aunque el coseno no.

## Pares representativos

### Similitud coseno

| Tipo | Par | 50d | 100d | 300d |
|---|---|---:|---:|---:|
| Relacionado | king – queen | 0.784 | 0.751 | 0.634 |
| Relacionado | cat – dog | 0.922 | 0.880 | 0.682 |
| Relacionado | hot – cold | 0.801 | 0.725 | 0.509 |
| Relacionado | love – hate | 0.646 | 0.570 | 0.453 |
| No relacionado | cat – airplane | 0.365 | 0.315 | 0.143 |
| No relacionado | banana – computer | 0.107 | 0.121 | 0.063 |
| No relacionado | river – pencil | 0.143 | 0.031 | 0.015 |
| No relacionado | table – happy | 0.540 | 0.416 | 0.260 |

Los pares relacionados tienen cosenos altos y los no relacionados, bajos. `table-happy` es una excepción con coseno moderado, probablemente por contexto compartido en el corpus.

### Producto escalar

| Tipo | Par | 50d | 100d | 300d |
|---|---|---:|---:|---:|
| Relacionado | king – queen | 21.88 | 27.59 | 30.78 |
| Relacionado | cat – dog | 19.74 | 25.00 | 28.78 |
| Relacionado | hot – cold | 20.22 | 24.42 | 23.04 |
| Relacionado | love – hate | 16.70 | 17.43 | 16.78 |
| No relacionado | cat – airplane | 7.65 | 8.32 | 5.57 |
| No relacionado | banana – computer | 3.09 | 4.31 | 2.96 |
| No relacionado | river – pencil | 4.92 | 1.23 | 0.78 |
| No relacionado | table – happy | 12.13 | 11.96 | 8.88 |

Dentro de cada dimensión, los pares relacionados suelen tener mayor producto escalar. Sin embargo, los valores absolutos cambian mucho entre 50d, 100d y 300d.

### Mapa de calor del coseno

![Mapa de coseno](figuras/glove_mapa_coseno.png)

El mapa de calor confirma la separación: los pares relacionados tienden al verde y los no relacionados al rojo/amarillo. La estructura se mantiene en las tres dimensiones, aunque en 50d los valores relacionados son algo más altos.

## Conclusiones de la Parte I

- El **coseno** es la medida más robusta para comparar dimensiones: separa relacionados (≈0.60–0.76) de no relacionados (≈0.07–0.18).
- El **producto escalar** ordena bien dentro de cada dimensión, pero su magnitud depende de la norma y no es comparable entre 50d, 100d y 300d.
- **50d ya captura la señal semántica principal** y es la opción más económica; 100d y 300d no mejoran el coseno de los pares relacionados.
- Algún par no relacionado con contexto compartido (`table-happy`) muestra un coseno moderado, así que conviene mirar el conjunto y no un único par.

---

# Parte II - Seq2Seq con atención

**Objetivo:** comparar embeddings aprendidos vs GloVe, atención Bahdanau vs Luong vs sin atención, y con/sin teacher forcing, analizando también el tamaño de los parámetros.

## Configuración

- Corpus `eng-fra.txt` filtrado: 11.445 pares; 10.000 entrenamiento, 945 validación y 500 para test/BLEU.
- Vocabularios: 4.601 palabras en francés y 2.991 en inglés.
- 100 unidades ocultas, batch 64, 8 épocas, Adam con `lr=0.001`, GPU RTX 2060.
- Métricas: pérdida NLL por token (ignorando padding), exactitud de token, coincidencia exacta y BLEU-4 con suavizado.
- GloVe 6B 100d congelado; cobertura del 43,9 % en francés y del 99,8 % en inglés.
- Prueba ligera previa: 2.000 pares, `hidden=32`, 2 épocas → 11,3 s; después se escaló a la rejilla completa.

## Tamaño de parámetros entrenables

| Componente | Aprendida + sin | Aprendida + Bahdanau | Aprendida + Luong | GloVe + sin | GloVe + Bahdanau | GloVe + Luong |
|---|---:|---:|---:|---:|---:|---:|
| Encoder.embedding | 460.100 | 460.100 | 460.100 | 0 | 0 | 0 |
| Encoder.GRU | 60.600 | 60.600 | 60.600 | 60.600 | 60.600 | 60.600 |
| Decoder.embedding | 299.100 | 299.100 | 299.100 | 0 | 0 | 0 |
| Decoder.attention | 0 | 20.301 | 10.000 | 0 | 20.301 | 10.000 |
| Decoder.GRU | 60.600 | 90.600 | 60.600 | 60.600 | 90.600 | 60.600 |
| Decoder.out | 302.091 | 302.091 | 601.191 | 302.091 | 302.091 | 601.191 |
| **Total** | **1.182.491** | **1.232.792** | **1.491.591** | **423.291** | **473.592** | **732.391** |

Los embeddings y la capa de salida concentran la mayor parte de los parámetros. Luong añade 601k en la salida (2H→V); Bahdanau añade 20k de atención y un GRU de 90,6k. GloVe elimina los parámetros de embedding y deja el total en 423k–732k.

## Resultados comparativos

| Embedding | Atención | TF | Train loss | Val loss | Token acc | Exact | BLEU | Tiempo (s) | Params |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|
| Aprendidos | Sin atención | Sí | 2.129 | 2.361 | 0.425 | 0.012 | 0.152 | 29.6 | 1.182.491 |
| Aprendidos | Sin atención | No | 2.682 | 2.843 | 0.417 | 0.002 | 0.164 | 22.3 | 1.182.491 |
| Aprendidos | Bahdanau | Sí | 1.820 | 2.073 | 0.483 | 0.032 | 0.216 | 41.3 | 1.232.792 |
| Aprendidos | Bahdanau | No | 2.373 | 2.570 | 0.496 | 0.020 | 0.206 | 36.6 | 1.232.792 |
| Aprendidos | Luong | Sí | 1.376 | 1.790 | 0.524 | 0.084 | **0.289** | 29.0 | 1.491.591 |
| Aprendidos | Luong | No | 2.180 | 2.453 | 0.505 | 0.036 | 0.230 | 28.6 | 1.491.591 |
| GloVe | Sin atención | Sí | 2.400 | 2.548 | 0.407 | 0.006 | 0.123 | 17.5 | 423.291 |
| GloVe | Sin atención | No | 2.801 | 2.919 | 0.419 | 0.000 | 0.162 | 17.6 | 423.291 |
| GloVe | Bahdanau | Sí | 2.375 | 2.489 | 0.444 | 0.010 | 0.146 | 34.2 | 473.592 |
| GloVe | Bahdanau | No | 2.708 | 2.828 | 0.465 | 0.002 | 0.164 | 39.5 | 473.592 |
| GloVe | Luong | Sí | 1.789 | 2.102 | 0.474 | 0.028 | 0.207 | 29.9 | 732.391 |
| GloVe | Luong | No | 2.196 | 2.453 | 0.504 | 0.020 | 0.227 | 31.7 | 732.391 |

La atención mejora el BLEU de forma clara. Luong es el mejor modelo (0.289 con embeddings aprendidos + TF). GloVe queda por debajo (máximo 0.227). El teacher forcing no siempre ayuda: con GloVe o sin atención, entrenar sin TF da un BLEU ligeramente mayor, aunque con peor pérdida de entrenamiento.

### BLEU por configuración

| Embedding | TF | Sin atención | Bahdanau | Luong |
|---|---|---:|---:|---:|
| Aprendidos | Sí | 0.152 | 0.216 | **0.289** |
| Aprendidos | No | 0.164 | 0.206 | 0.230 |
| GloVe | Sí | 0.123 | 0.146 | 0.207 |
| GloVe | No | 0.162 | 0.164 | **0.227** |

El patrón se repite: Luong > Bahdanau > sin atención, y embeddings aprendidos > GloVe. La mejor combinación es aprendidos + Luong + teacher forcing.

![BLEU por configuración](figuras/seq2seq_bleu_configs.png)

### Curvas de pérdida

![Curvas de pérdida](figuras/seq2seq_curvas_val.png)

Con teacher forcing la pérdida baja más rápido y alcanza valores menores en entrenamiento. Sin TF el modelo tarda más, aunque en algunos casos generaliza ligeramente mejor en BLEU. GloVe parte de una pérdida más alta por la cobertura incompleta del francés.

### Tiempo y parámetros

![Tiempo y parámetros](figuras/seq2seq_tiempos_params.png)

Bahdanau es el más costoso (~34-41 s) por el GRU 2H y la atención aditiva. Luong (~29-32 s) es más rápido y obtiene mejor BLEU. GloVe reduce parámetros y tiempo en las configuraciones sin atención, pero no compensa la pérdida de calidad.

### Desglose de parámetros por componente

![Reparto de parámetros por componente](figuras/seq2seq_parametros.png)

Los embeddings y la capa de salida son los bloques dominantes; la atención solo añade 10k–20k parámetros. Luong es el más grande por la salida 2H→V.

## Conclusiones de la Parte II

- **La atención es el cambio más importante.** Con embeddings aprendidos y TF, el BLEU sube de 0.152 (sin atención) a 0.216 (Bahdanau) y 0.289 (Luong).
- **Luong obtiene el mejor resultado global** (0.289) y es más rápido que Bahdanau porque su GRU recibe solo el embedding y la atención se aplica en la salida.
- **El teacher forcing ayuda sobre todo con embeddings aprendidos y atención** (Luong 0.289 vs 0.230; Bahdanau 0.216 vs 0.206). Con GloVe o sin atención, no TF da un BLEU algo mayor.
- **GloVe no mejora a los embeddings aprendidos.** El mejor resultado con GloVe es 0.227 frente a 0.289. GloVe 6B es inglés y solo cubre el 43,9 % del vocabulario francés.
- **Parámetros y coste:** embeddings y salida dominan; la atención aporta 10k–20k parámetros. GloVe reduce los parámetros entrenables (0,42–0,73 M), pero no compensa la pérdida de calidad. La mejor relación calidad/coste es **aprendidos + Luong + teacher forcing**.

---

# Conclusión general

GloVe captura información semántica útil y el coseno es una medida estable entre dimensiones, pero para traducción los embeddings aprendidos y la atención resultan más eficaces. GloVe 100d no compensa su baja cobertura del francés, mientras que la atención, especialmente Luong, y el teacher forcing dan los mejores resultados. La configuración recomendada es **embeddings aprendidos + Luong + teacher forcing**.
