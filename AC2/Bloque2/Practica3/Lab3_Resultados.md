# Lab3 - Resultados

## Parte I - Copy-Delay Task

### 1. ¿Qué hace el código proporcionado?

#### 1.1. La tarea

El código implementa la **tarea de copia con retardo** (*copy-delay task*). Para un retardo $d$ se genera una secuencia de longitud $2d$:

- **Primera mitad** ($t=0,\dots,d-1$): vectores binarios aleatorios de tamaño 5, cada componente de una Bernoulli(0.5). Es la información que hay que recordar.
- **Segunda mitad** ($t=d,\dots,2d-1$): la entrada es todo ceros.
- **Objetivo**: la primera mitad del objetivo es todo ceros; la segunda debe ser **exactamente la copia de la primera mitad de la entrada**.

El modelo debe **almacenar en su estado oculto** los $d$ vectores y **reproducirlos en orden** cuando la entrada ya es cero. El retardo $d$ controla la longitud de la dependencia temporal a mantener.

#### 1.2. Cálculo del error y de la accuracy

La pérdida se calcula **solo en la segunda mitad** de la secuencia:

$$
\mathcal{L} = \mathrm{BCEWithLogitsLoss}\big(\text{output}[:, d:, :],\ \text{target}[:, d:, :]\big)
$$

No se penaliza la primera mitad: allí el objetivo es cero y el modelo aún no tiene que copiar. La accuracy también se evalúa solo en la segunda mitad: se aplica sigmoide, se umbraliza en 0.5 y se compara con el objetivo promediando sobre todos los elementos.

#### 1.3. ¿Por qué tiene sentido esta tarea?

- **Aísla la memoria a largo plazo**: la única forma de resolverla es retener información durante $d$ pasos; no hay pistas externas.
- **Dificultad controlable**: al aumentar $d$ se alarga la dependencia y se pone a prueba la capacidad de evitar el desvanecimiento del gradiente.
- **Datos aleatorios**: no se puede memorizar un patrón fijo, lo que impide soluciones triviales.
- **La línea base del azar es 0.5**: predecir siempre cero acierta el 50 %; una accuracy ~0.5 indica que el modelo **emite ceros** y ha perdido la información.
- **Motiva el uso de compuertas**: una RNN simple sufre gradiente que se desvanece y debería degradarse antes que una LSTM/GRU.

#### 1.4. ¿Por qué la LSTM del código original parece peor?

Con la configuración por defecto (`hidden_size=32`, una capa, `lr=0.01`, `max_epochs=15`, `patience=3`), la LSTM no está entrenada de forma justa: tiene más parámetros, necesita más épocas para aprender a mantener el estado y el *early stopping* puede detenerla pronto. En la figura inicial cae a ~0.5 en retardos largos, mientras que la RNN se queda en 0.5–0.65. Esa diferencia no demuestra que la LSTM sea peor, sino que **la comparación por defecto no es justa**.

![Resultados con la configuración por defecto del notebook original](figs/baseline.png)

### 2. Metodología experimental

- **Hardware**: NVIDIA RTX 2060 (CUDA), PyTorch 2.14.
- **Modelos comparados**: `VanillaRNN` y `GRUModel` (una GRU sustituye a la LSTM original por eficiencia; ambas son RNN con compuertas).
- **Búsqueda de hiperparámetros**: mismo espacio y presupuesto para ambos modelos. Tamaños ocultos 32/64/96/128, `lr` entre 0.002 y 0.01 y 1 o 2 capas, sobre los retardos de validación $d=9$ y $d=25$ (una ejecución por configuración, hasta 100 épocas, paciencia 20, recorte de gradiente 1.0).
- **Configuraciones finales** (mejor accuracy media en la búsqueda):
  - **RNN**: `hidden=64`, `lr=0.002`, `layers=2`.
  - **GRU**: `hidden=96`, `lr=0.01`, `layers=2`.
- **Protocolo de comparación final**: los 8 retardos de la figura original ($d=1,5,9,13,17,21,25,29$), **5 ejecuciones independientes** por retardo y modelo, `max_epochs=200`, `patience=30`, `batch_size=32`, 100 pasos de entrenamiento por época y recorte de gradiente 1.0. Todos se evalúan sobre las **mismas secuencias de test** (semilla fija); se reporta media $\pm$ desviación típica.

#### 2.1. Resultados de la búsqueda

| Modelo | hidden | lr | capas | acc d=9 | acc d=25 | acc media | épocas medias | tiempo (s) |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| GRU | 96 | 0.010 | 2 | 1.000 | 0.903 | 0.951 | 99.5 | 68.9 |
| GRU | 128 | 0.010 | 2 | 1.000 | 0.869 | 0.934 | 91.5 | 64.1 |
| GRU | 64 | 0.010 | 1 | 1.000 | 0.753 | 0.877 | 100.0 | 62.9 |
| GRU | 128 | 0.007 | 2 | 1.000 | 0.600 | 0.800 | 59.5 | 42.6 |
| RNN | 64 | 0.002 | 2 | 1.000 | 0.700 | 0.850 | 80.5 | 49.5 |
| RNN | 32 | 0.005 | 2 | 0.904 | 0.699 | 0.801 | 61.0 | 40.0 |
| RNN | 64 | 0.005 | 2 | 0.997 | 0.500 | 0.749 | 54.5 | 35.5 |
| RNN | 128 | 0.010 | 1 | 0.686 | 0.500 | 0.593 | 35.5 | 20.9 |

**Observaciones:**

- En la RNN, bajar la tasa de aprendizaje y usar 2 capas ayuda mucho; un tamaño oculto grande con `lr=0.01` y una capa es inestable.
- En la GRU gana `hidden=96`, `lr=0.01`, 2 capas. La de `hidden=128`, `lr=0.007` queda por debajo porque necesita más de 100 épocas (con 200 alcanzó ~1.0 en $d=25$ y $d=29$).
- La GRU obtiene una accuracy media claramente superior a la RNN con el mismo presupuesto.

### 3. Resultados

#### 3.1. Curvas de aprendizaje con la configuración por defecto

![Curvas de aprendizaje con la configuración por defecto](figs/learning_curves_default.png)

Con `hidden=32`, `lr=0.01`, una capa y 40 épocas (sin *early stopping*):

- Para $d=9$ ambos aprenden, pero la GRU acaba por encima de la RNN (0.922 frente a 0.890).
- Para $d=25$ ambos se quedan en 0.67–0.70. La GRU permanece en 0.5 unas 14 épocas antes de aprender; con `max_epochs=15` y `patience=3` se habría detenido antes.
- Esto confirma que el peor resultado de la LSTM original era un problema de **presupuesto de entrenamiento**, no del modelo.

#### 3.2. Comparación final RNN vs GRU

| Delay | RNN media | RNN std | GRU media | GRU std | GRU − RNN |
|---:|---:|---:|---:|---:|---:|
| 1 | 1.0000 | 0.0000 | 1.0000 | 0.0000 | 0.0000 |
| 5 | 1.0000 | 0.0000 | 1.0000 | 0.0000 | 0.0000 |
| 9 | 1.0000 | 0.0000 | 0.9997 | 0.0003 | -0.0003 |
| 13 | 0.9594 | 0.0535 | 0.9991 | 0.0007 | 0.0397 |
| 17 | 0.8787 | 0.1078 | 0.9990 | 0.0009 | 0.1203 |
| 21 | 0.7567 | 0.0762 | 0.8926 | 0.1178 | 0.1359 |
| 25 | 0.7206 | 0.0434 | 0.8320 | 0.1120 | 0.1114 |
| 29 | 0.6627 | 0.1079 | 0.8391 | 0.0709 | 0.1764 |

![Comparación final RNN vs GRU](figs/final_comparison.png)

**Conclusiones de la tabla:**

- Para $d=1$ y $d=5$ ambos son perfectos; en $d=9$ siguen prácticamente perfectos.
- En $d=13$ y $d=17$ la GRU se mantiene por encima de 0.999, mientras la RNN baja a 0.959 y 0.879.
- La diferencia crece con el retardo: en $d=21$ la RNN baja a 0.757 y la GRU a 0.893; en $d=25$ a 0.721 frente a 0.832; en $d=29$ a 0.663 frente a 0.839.
- La RNN muestra **varianza alta** en retardos largos (desviación 0.11 en $d=17$ y $d=29$), señal de entrenamientos inestables. La GRU es más consistente hasta $d=17$.
- Frente a la figura inicial, la mejora es notable: la RNN pasa de ~0.51 a 0.663 en $d=29$ y la GRU (sustituyendo a la LSTM) de ~0.50 a 0.839.

#### 3.3. Curvas de aprendizaje con los hiperparámetros optimizados

![Curvas de aprendizaje con los hiperparámetros optimizados](figs/learning_curves_optimized.png)

En $d=25$ con las configuraciones finales:

- La RNN se estanca en ~0.70 tras las primeras ~30 épocas y ya no mejora.
- La GRU sigue mejorando muchas más épocas y alcanza ~0.90 en la ejecución mostrada.
- Esto confirma que la GRU aprovecha mejor el entrenamiento largo; su ventaja no es solo un efecto de la inicialización.

### 4. Conclusiones

1. **La tarea es adecuada para comparar memoria recurrente**: obliga a retener información aleatoria durante $d$ pasos y la accuracy de azar (0.5) permite detectar cuándo el modelo deja de copiar.
2. **La configuración por defecto infraentrena a ambos modelos**: la LSTM/GRU necesita más épocas que la RNN; con 15 épocas y paciencia 3 se detiene antes de aprender.
3. **La optimización de hiperparámetros es determinante**: una RNN con `lr` bajo, 2 capas y más épocas mejora mucho; una GRU con 2 capas y `lr` moderado alcanza accuracy casi perfecta hasta $d=17$.
4. **La GRU supera claramente a la RNN simple en dependencias largas**: la RNN se degrada de forma progresiva y muestra alta varianza; la GRU mantiene la información mucho mejor, coherente con el papel de las compuertas.
5. **La memoria tiene límites**: para $d\ge 21$ la GRU también pierde accuracy (0.83–0.89), pero sigue siendo entre 0.11 y 0.18 puntos mejor que la RNN.
6. **Sobre LSTM vs GRU**: se usó GRU por eficiencia, pero ambas son RNN con compuertas. El mal comportamiento inicial de la LSTM era un problema de entrenamiento; con presupuesto adecuado, una RNN con compuertas es la opción recomendada para memoria a largo plazo.

---

## Parte II - Análisis de sentimientos en IMDB (GRU: Learnt vs GloVe)

### 5. Planteamiento, resultados y conclusiones

#### 5.1. Planteamiento y configuración

- **Datos**: `IMDB Dataset10M.csv` (10 000 reseñas, 50.28 % positivas / 49.72 % negativas). Etiqueta binaria (`positive`/`negative`) usada como valoración. Split del notebook: 40 % train+val y 60 % test; el 40 % se divide en 50 % train y 50 % validación → **2000 train / 2000 val / 6000 test**.
- **Preprocesado**: eliminación de HTML, puntuación y stopwords; minúsculas; tokenización; vocabulario de **10 194** palabras (frecuencia mínima 5). Secuencias truncadas/rellenadas a **100** tokens.
- **Modelo**: GRU bidireccional de 2 capas, `embedding_dim=100`, `dropout=0.5`, salida sigmoide, `BCELoss`, Adam, `batch_size=64`, **6 épocas**. Se usa GRU en lugar de LSTM por eficiencia.
- **Embeddings comparados**:
  - **Learnt**: inicialización aleatoria y entrenamiento desde cero.
  - **GloVe**: `glove.6B.100d` (9 990 vectores encontrados), probando **congelado** y con **fine-tuning**.
- **Búsqueda reducida**: `hidden_dim ∈ {64, 128}`, `lr ∈ {0.001, 0.002}`. La mejor configuración de cada enfoque se elige por accuracy de validación y se evalúa una vez en test.

#### 5.2. Resultados de la búsqueda

| Embedding | Freeze | hidden | lr | Val Acc | Val Loss | Test Acc | Test Loss | Tiempo (s) |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| GloVe | Sí | 128 | 0.002 | **0.8015** | 0.4803 | **0.7913** | 0.4938 | 25.31 |
| GloVe | No | 64 | 0.002 | 0.7945 | 0.8211 | 0.7822 | 0.8349 | 25.56 |
| GloVe | Sí | 128 | 0.001 | 0.7900 | 0.4944 | 0.7788 | 0.5202 | 25.92 |
| GloVe | No | 128 | 0.001 | 0.7855 | 0.6618 | 0.7670 | 0.7185 | 24.98 |
| GloVe | No | 128 | 0.002 | 0.7845 | 0.8384 | 0.7667 | 0.8852 | 24.71 |
| GloVe | Sí | 64 | 0.002 | 0.7835 | 0.4888 | 0.7783 | 0.4986 | 24.90 |
| GloVe | No | 64 | 0.001 | 0.7635 | 0.6682 | 0.7678 | 0.6626 | 23.66 |
| GloVe | Sí | 64 | 0.001 | 0.7580 | 0.5396 | 0.7518 | 0.5440 | 22.88 |
| Learnt | – | 64 | 0.002 | **0.6870** | 1.1011 | **0.6793** | 1.1312 | 24.31 |
| Learnt | – | 64 | 0.001 | 0.6860 | 0.7804 | 0.6728 | 0.7920 | 23.95 |
| Learnt | – | 128 | 0.002 | 0.6750 | 1.3774 | 0.6780 | 1.3456 | 25.48 |
| Learnt | – | 128 | 0.001 | 0.6660 | 0.9834 | 0.6665 | 0.9560 | 27.16 |

**Observaciones:**

- **GloVe domina en todas las configuraciones**. La mejor es `hidden=128`, `lr=0.002` y embedding **congelado** (val 80.15 %, test 79.13 %).
- El **fine-tuning de GloVe no aporta** en este dataset pequeño: la mejor variante queda en 79.45 % de validación y 78.22 % de test, con pérdida de test mucho mayor (0.835 frente a 0.494).
- En **Learnt**, la mejor validación (`hidden=64`, `lr=0.002`) es también la más **sobreajustada** (pérdida de test 1.13). La de `lr=0.001` tiene pérdida mucho menor (0.79) y accuracy casi idéntica (67.28 %), preferible si se prioriza la calibración.

#### 5.3. Comparación final en test

| Enfoque | Configuración | Test Loss | Test Acc | Precision | Recall | F1 | Tiempo (s) |
|---|---|---:|---:|---:|---:|---:|---:|
| Learnt | hidden=64, lr=0.002, sin freeze | 1.1312 | 0.6793 | 0.6716 | 0.7090 | 0.6898 | 24.31 |
| GloVe | hidden=128, lr=0.002, freeze=True | **0.4938** | **0.7913** | **0.7892** | **0.7981** | **0.7937** | 25.31 |

*Precision, Recall y F1 corresponden a la clase positiva.*

**Referencia:** la LSTM original del notebook (GloVe congelado, `hidden=128`, `lr=0.001`, 5 épocas) obtuvo **71.17 %** de accuracy y pérdida 0.572 en test. La GRU con la mejor configuración de GloVe sube a **79.13 %**, aunque la comparación no es puramente arquitectónica porque también cambian `lr` y épocas.

![Comparación de test accuracy y F1 entre embeddings Learnt y GloVe](figs/imdb_comparison.png)

*Figura 5.1. Test accuracy y F1 de la mejor configuración de cada embedding.*

#### 5.4. Reseñas cercanas al umbral

Se seleccionan las reseñas de test con `P(positiva)` más próxima a 0.5 para cada modelo.

| Enfoque | idx | Real | P(positiva) | Pred | Extracto |
|---|---:|---:|---:|---:|---|
| Learnt | 1396 | 1 | 0.5002 | 1 | "For all of the Has-Beens or Never Was's or for the curious, this film is for you..." |
| Learnt | 4697 | 0 | 0.4993 | 0 | "It starts out like a very serious social commentary... But then just as quickly..." |
| Learnt | 3849 | 0 | 0.5023 | 1 | "Im hoping this was made before Half Past Dead... it was rubbish..." |
| GloVe | 5723 | 0 | 0.5000 | 1 | "My main criticism with the movie is the animation... it was very poor..." |
| GloVe | 2512 | 1 | 0.5003 | 1 | "Excellent episode movie ala Pulp Fiction. 7 days - 7 suicides..." |
| GloVe | 322 | 1 | 0.4996 | 0 | "The arch title doesn't fit this gentle romantic comedy..." |

| Enfoque | Conf. media en aciertos | Conf. media en fallos | n con \|p−0.5\|<0.1 | Accuracy en esa zona |
|---|---:|---:|---:|---:|
| Learnt | 0.8732 | 0.7875 | 246 | 0.4797 |
| GloVe | 0.7877 | 0.5655 | 399 | 0.5288 |

*Confianza = 2·|p−0.5| (0 = totalmente inseguro, 1 = totalmente seguro).*

**Interpretación:**

- En la zona ambigua ambos están **prácticamente al nivel del azar** (47.97 % y 52.88 %), como corresponde a reseñas mixtas o de sentimiento poco claro.
- Los ejemplos mezclan elogios y quejas, ironía o comparaciones; el modelo no capta bien esa composición.
- **Learnt es más confiado que GloVe**, incluso al equivocarse (confianza media en fallos 0.79 frente a 0.57), coherente con el sobreajuste y la alta pérdida de test.
- **GloVe tiene más casos cerca del umbral** (399 frente a 246) y errores menos seguros: sus probabilidades están mejor calibradas.

![Distribución de P(positiva) por clase real para Learnt y GloVe](figs/imdb_near_threshold.png)

*Figura 5.2. Distribución de P(positiva) por clase real; la línea discontinua marca el umbral 0.5.*

#### 5.5. Conclusiones

1. **GloVe es la mejor opción para este problema y tamaño de datos**: mejora la accuracy en ~11 puntos (79.13 % frente a 67.93 %) y reduce la pérdida de test de 1.13 a 0.49.
2. **Entrenar embeddings desde cero con solo 2000 reseñas no es suficiente**: el modelo Learnt sobreajusta, produce probabilidades sobreconfiadas y generaliza peor.
3. **Congelar GloVe es mejor que hacer fine-tuning**: el corpus externo aporta representaciones generales y el dataset es demasiado pequeño para adaptarlas sin sobreajustar.
4. **Cerca del umbral ambos son básicamente aleatorios**: la accuracy en `|p−0.5|<0.1` es ~0.48–0.53.
5. **Mejores parámetros encontrados**:
   - **Learnt**: `hidden_dim=64`, `lr=0.002`, 2 capas, `dropout=0.5`, 6 épocas (si se prioriza calibración, `lr=0.001`).
   - **GloVe**: `hidden_dim=128`, `lr=0.002`, embedding **congelado**, 2 capas, `dropout=0.5`, 6 épocas.
   - Comunes: `embedding_dim=100`, `batch_size=64`, `max_length=100`, Adam, `BCELoss`.

---

## Parte III - Predicción del siguiente carácter con GRU/LSTM

### 6. Planteamiento, resultados y conclusiones

#### 6.1. Planteamiento y configuración

- **Tarea**: predecir el siguiente carácter de *The Time Machine* (ventanas de 20 caracteres, `future_steps=1`), con el mismo preprocesado y split 30/10/60 de Lab2 (vocabulario de 29 símbolos).
- **Modelo**: se sustituye la `nn.RNN` vanilla por una `nn.GRU` (modelo principal, por eficiencia) y se entrena una `nn.LSTM` de referencia con el mismo protocolo.
- **Protocolo optimizado de Lab2**: one-hot congelado (`torch.eye(V)`), mini-batches de 128, Adam (`lr=0.002`, `betas=(0.5,0.999)`), init ortogonal por bloques en `weight_hh`, Xavier en `weight_ih`, dropout 0.2, recorte de gradiente 1.0, 20 épocas y `patience=5`.
- **Selección**: `hidden_size ∈ {64, 128, 256}` para GRU; la mejor se elige por pérdida de validación. La LSTM se entrena con el `hidden_size` ganador.
- **Métrica**: `PPL = exp(test_loss)`.

#### 6.2. Resultados de GRU y LSTM

| Modelo | Hidden | Test Acc | Test Loss | PPL | Tiempo (s) | Épocas |
|---|---:|---:|---:|---:|---:|---:|
| GRU | 64 | 54.67 % | 1.5124 | 4.54 | 27.42 | 20 |
| GRU | 128 | 55.57 % | 1.4832 | 4.41 | 18.60 | 14 |
| **GRU** | **256** | **56.25 %** | **1.4640** | **4.32** | 21.92 | 11 |
| LSTM | 256 | 55.63 % | 1.4760 | 4.38 | 21.98 | 11 |

La GRU mejora de forma monótona con el tamaño oculto. `H=256` es la mejor en validación y en test, y el early stopping la detiene en la época 11.

![Accuracy y perplejidad de GRU frente a la Vanilla RNN](figs/nextchar_gru_accuracy_ppl.png)

*Figura 6.1. Accuracy vs hidden size para GRU y comparación de perplejidad con la Vanilla RNN.*

![Curvas de pérdida train/val para GRU H=64, 128 y 256](figs/nextchar_gru_loss_curves.png)

*Figura 6.2. Train vs Val Loss para las tres configuraciones de GRU.*

#### 6.3. Comparación con la Vanilla RNN

| Modelo | Test Acc | Test Loss | PPL | Tiempo (s) |
|---|---:|---:|---:|---:|
| Vanilla RNN original (H=64) | 36.75 % | 2.1748 | 8.80 | — |
| Vanilla RNN mejorada (H=128) | 52.17 % | 1.6043 | 4.97 | 30.30 |
| **GRU (H=256)** | **56.25 %** | **1.4640** | **4.32** | 21.92 |
| LSTM (H=256) | 55.63 % | 1.4760 | 4.38 | 21.98 |

- **Frente a la RNN original**: la GRU sube +19.50 puntos de accuracy y baja la perplejidad de 8.80 a 4.32. La comparación mezcla arquitectura y esquema de entrenamiento (la original era full-batch), así que no es puramente arquitectónica.
- **Frente a la RNN mejorada** (mismo protocolo): la GRU sube +4.08 puntos (56.25 % vs 52.17 %) y baja la perplejidad de 4.97 a 4.32. Esta es la comparación justa de arquitectura.
- **GRU vs LSTM**: con `H=256` la GRU es ligeramente mejor (56.25 % / PPL 4.32 vs 55.63 % / PPL 4.38) y prácticamente igual de rápida; la diferencia es pequeña, coherente con que ambas son RNN con compuertas.
- **Perplejidad**: 4.32 significa reducir la incertidumbre media a elegir entre ~4.3 caracteres por paso, frente a 29 de una predicción uniforme y 8.8 de la RNN original.

#### 6.4. Conclusiones

1. **La GRU es la mejor opción de las probadas**: `H=256` obtiene 56.25 % y PPL 4.32, superando a la Vanilla RNN mejorada (52.17 %, PPL 4.97) y a la original (36.75 %, PPL 8.80).
2. **La ventaja de las compuertas es real pero moderada** en esta tarea de ventana corta (20 caracteres): +4.08 puntos sobre la RNN mejorada. La mayor parte de la mejora de Lab2 venía del mini-batch y del protocolo de entrenamiento.
3. **El tamaño oculto ayuda**: de `H=64` a `H=256` la accuracy sube de 54.67 % a 56.25 % y la PPL baja de 4.54 a 4.32, con early stopping actuando antes en los modelos grandes.
4. **GRU y LSTM quedan muy cerca** (56.25 % / 4.32 vs 55.63 % / 4.38); para este problema y presupuesto, GRU es la opción más eficiente.
5. **Parámetros óptimos**: GRU de 1 capa, `hidden_size=256`, one-hot congelado, `batch_size=128`, `lr=0.002`, `betas=(0.5,0.999)`, `dropout=0.2`, `patience=5`, recorte de gradiente 1.0, hasta 20 épocas (parada real en 11), init ortogonal en `weight_hh` y Xavier en `weight_ih`.
