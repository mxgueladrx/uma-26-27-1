# Práctica 4 — Seq2Seq con atención

**Objetivo:** comparar embeddings aprendidos vs GloVe, atención Bahdanau vs Luong vs sin atención, y con/sin teacher forcing en un modelo seq2seq francés→inglés, analizando también el tamaño de los parámetros.

## Configuración experimental

- Corpus `eng-fra.txt` filtrado: 11.445 pares; 10.000 entrenamiento, 1.445 validación y 500 para BLEU.
- Vocabularios: 4.601 palabras en francés y 2.991 en inglés.
- 100 unidades ocultas, batch 64, 8 épocas, Adam con lr=0.001, GPU RTX 2060.
- Métricas: pérdida de entrenamiento, pérdida de validación, exactitud de token, exactitud exacta y BLEU-4 con suavizado.
- GloVe 6B 100d congelado; cobertura del 43,9 % en francés y del 99,9 % en inglés.

## Tamaño de parámetros entrenables

| Componente | Aprendidos + Bahdanau | Aprendidos + Luong | Aprendidos + Sin atención | GloVe + Bahdanau |
|---|---:|---:|---:|---:|
| Encoder.embedding | 460.100 | 460.100 | 460.100 | 0 |
| Encoder.GRU | 60.600 | 60.600 | 60.600 | 60.600 |
| Decoder.embedding | 299.100 | 299.100 | 299.100 | 0 |
| Decoder.attention | 20.301 | 10.000 | 0 | 20.301 |
| Decoder.GRU | 90.600 | 60.600 | 60.600 | 90.600 |
| Decoder.out | 302.091 | 601.191 | 302.091 | 302.091 |
| **Total** | **1.232.792** | **1.491.591** | **1.182.491** | **473.592** |

Los embeddings y la capa de salida dominan el modelo. Luong añade parámetros en la salida porque concatena contexto (2H→V); Bahdanau los añade en el GRU y en la atención. GloVe reduce mucho los parámetros entrenables porque congela los embeddings.

## Resultados comparativos

| Embedding | Atención | TF | Train loss | Val loss | BLEU | Token acc | Exact | Tiempo (s) | Params |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|
| Aprendidos | Sin atención | Con TF | 2.029 | 2.333 | 0.129 | 0.402 | 0.016 | 17.4 | 1.182.491 |
| Aprendidos | Sin atención | Sin TF | 2.694 | 2.904 | 0.127 | 0.470 | 0.006 | 17.4 | 1.182.491 |
| Aprendidos | Bahdanau | Con TF | 1.799 | 2.102 | 0.218 | 0.479 | 0.046 | 32.7 | 1.232.792 |
| Aprendidos | Bahdanau | Sin TF | 2.356 | 2.578 | 0.177 | 0.512 | 0.018 | 32.8 | 1.232.792 |
| Aprendidos | Luong | Con TF | 1.348 | 1.810 | **0.330** | 0.546 | 0.132 | 26.3 | 1.491.591 |
| Aprendidos | Luong | Sin TF | 2.034 | 2.333 | 0.259 | 0.554 | 0.060 | 26.5 | 1.491.591 |
| GloVe | Sin atención | Con TF | 2.366 | 2.559 | 0.090 | 0.385 | 0.004 | 15.8 | 423.291 |
| GloVe | Sin atención | Sin TF | 2.863 | 3.022 | 0.112 | 0.454 | 0.000 | 16.0 | 423.291 |
| GloVe | Bahdanau | Con TF | 2.248 | 2.414 | 0.154 | 0.449 | 0.018 | 31.9 | 473.592 |
| GloVe | Bahdanau | Sin TF | 2.743 | 2.893 | 0.119 | 0.472 | 0.000 | 31.7 | 473.592 |
| GloVe | Luong | Con TF | 2.000 | 2.307 | 0.148 | 0.418 | 0.014 | 24.6 | 732.391 |
| GloVe | Luong | Sin TF | 2.364 | 2.628 | 0.183 | 0.513 | 0.020 | 25.0 | 732.391 |

### BLEU por configuración

| Embedding | TF | Sin atención | Bahdanau | Luong |
|---|---|---:|---:|---:|
| Aprendidos | Con TF | 0.129 | 0.218 | **0.330** |
| Aprendidos | Sin TF | 0.127 | 0.177 | 0.259 |
| GloVe | Con TF | 0.090 | 0.154 | 0.148 |
| GloVe | Sin TF | 0.112 | 0.119 | 0.183 |

![Curvas de validación](figuras/curvas_val.png)

![BLEU por configuración](figuras/bleu_configs.png)

![Tiempo y parámetros](figuras/tiempos_params.png)

![Reparto de parámetros por componente](figuras/parametros.png)

![Atención de Bahdanau](figuras/atencion.png)

## Conclusiones

- **La atención es el cambio más importante.** Con embeddings aprendidos y teacher forcing, el BLEU sube de 0.129 (sin atención) a 0.218 (Bahdanau) y 0.330 (Luong). El vector de contexto calculado por atención mejora la alineación entre entrada y salida.
- **El teacher forcing acelera y mejora** a los modelos aprendidos (Luong 0.330 vs 0.259; Bahdanau 0.218 vs 0.177; sin atención 0.129 vs 0.127). En GloVe no siempre: Luong sin TF (0.183) supera a Luong con TF (0.148).
- **GloVe no mejora a los embeddings aprendidos.** El mejor resultado con GloVe es 0.183 frente a 0.330 con embeddings aprendidos. GloVe 6B es inglés y solo cubre el 43,9 % del vocabulario francés de entrada, así que muchas representaciones no son semánticamente válidas para el francés.
- **Parámetros:** embeddings y salida son los bloques dominantes; la atención aporta solo 10k–20k parámetros. Luong es el modelo más grande (1,49 M) por la salida 2H→V, pero también el que mejor BLEU obtiene. GloVe reduce los parámetros entrenables (0,42–0,73 M) sin compensar la pérdida de calidad.
- **Coste:** sin atención ~17 s, Luong ~26 s y Bahdanau ~33 s por configuración. La mejor relación calidad/coste es **embeddings aprendidos + Luong + teacher forcing**.
- **Conclusión general:** para este corpus y presupuesto, la atención aporta la mejora más clara; GloVe no es útil en la parte francesa y el teacher forcing es recomendable salvo en configuraciones con embeddings congelados.
