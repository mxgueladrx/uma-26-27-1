# Lab 2 — Clasificación de nombres con una RNN a nivel de carácter

Resumen de los experimentos y resultados del cuaderno `Lab2_RNN_PredictingNames.ipynb`.

## Objetivo y datos

Clasificar apellidos por idioma de origen leyendo el nombre carácter a carácter. Se usan 14 idiomas (14 ficheros `data/names/[Idioma].txt`), con **19.733 nombres** en total, repartidos en **16.774 de entrenamiento** y **2.959 de test** (split 85/15).

Cada nombre se limpia a ASCII y se codifica como una secuencia de vectores one-hot de **58 posiciones** (`a-z`, `A-Z`, espacio, `.,;'` y `_`).

### Distribución del dataset

| Idioma | Nombres | % |
|---|---:|---:|
| Russian | 9.408 | 47,7 % |
| English | 3.668 | 18,6 % |
| Arabic | 2.000 | 10,1 % |
| Japanese | 991 | 5,0 % |
| German | 724 | 3,7 % |
| Italian | 709 | 3,6 % |
| Czech | 519 | 2,6 % |
| Spanish | 298 | 1,5 % |
| Dutch | 297 | 1,5 % |
| French | 277 | 1,4 % |
| Chinese | 268 | 1,4 % |
| Irish | 232 | 1,2 % |
| Greek | 203 | 1,0 % |
| Polish | 139 | 0,7 % |
| **Total** | **19.733** | **100 %** |

## Modelo base

Arquitectura: one-hot 58 → `nn.RNN(58, 128)` → `Linear(128, 14)` → `LogSoftmax`, con pérdida `NLLLoss`. Entrenamiento con SGD (lr = 0.05), 30 épocas y mini-batches de 64 (bucle por muestra).

| Métrica | Valor |
|---|---:|
| Accuracy | 0.8009 |
| F1 ponderado | 0.7886 |
| Tiempo de entrenamiento | 525,2 s |
| Pérdida (ép. 5 → ép. 30) | 0.9048 → 0.4563 |

La pérdida media por lote baja de **0.9048** en la época 5 a **0.4563** en la época 30.

![Curva de pérdida del modelo base](figs/PredictingNames/curva_loss_original.png)

![Matriz de confusión del modelo base](figs/PredictingNames/matriz_confusion_original.png)

## Experimentos de hiperparámetros

Se sustituyó el bucle por muestra por `DataLoader` + `pad_sequence`/`pack_padded_sequence`, reduciendo el tiempo de **525 s a ~38 s (≈93 % menos)**. Sobre esa base se ejecutó una rejilla de **9 experimentos** de 30 épocas, variando un hiperparámetro cada vez.

| # | Hidden | LR | Batch | Seq. len | Accuracy | F1 | Tiempo (s) |
|---:|---:|---:|---:|:---:|---:|---:|---:|
| 0 | 128 | 0.05 | 64 | completa | 0.7675 | 0.7643 | 37,60 |
| 1 | 32 | 0.05 | 64 | completa | 0.7783 | 0.7550 | 37,52 |
| 2 | 256 | 0.05 | 64 | completa | 0.7695 | 0.7685 | 38,29 |
| 3 | 128 | 0.01 | 64 | completa | 0.7252 | 0.6728 | 37,49 |
| 4 | 128 | 0.10 | 64 | completa | 0.7709 | 0.7721 | 37,86 |
| 5 | 128 | 0.05 | 32 | completa | **0.8006** | **0.7941** | 61,95 |
| 6 | 128 | 0.05 | 128 | completa | 0.7486 | 0.7376 | 26,72 |
| 7 | 128 | 0.05 | 64 | 4 | 0.6026 | 0.5380 | 32,98 |
| 8 | 128 | 0.05 | 64 | 7 | 0.7377 | 0.7044 | 33,64 |

Observaciones principales:

- **Batch 32** es la mejor configuración (0.8006 / 0.7941), iguala al modelo original pero **8,5× más rápido**.
- **Batch 128** acelera aún más (26,7 s) pero baja a 0.7486.
- **Truncar la secuencia** a 4 o 7 caracteres es lo más dañino (se pierden los sufijos).
- Cambios de **hidden** y **lr** quedan dentro del ruido con un solo seed; lr = 0.01 se estanca (0.7252).

## Mejora arquitectónica

`ImprovedCharRNN`: **2 capas bidireccionales**, dropout 0.3, Adam (lr = 0.001), batch 32 y 30 épocas.

| Modelo | Accuracy | F1 | Tiempo |
|---|---:|---:|---:|
| Base original | 0.8009 | 0.7886 | 525 s |
| Base reproducible (grid) | 0.7675 | 0.7643 | 37,6 s |
| **ImprovedCharRNN** | **0.8378** | **0.8313** | 134,0 s |

Gana **+3,7 puntos** sobre el original y **+7,0** sobre la base reproducible, siendo ~4× más rápido que el original.

![Curva de pérdida del modelo mejorado](figs/PredictingNames/curva_loss_mejorada.png)

![Matriz de confusión del modelo mejorado](figs/PredictingNames/matriz_confusion_mejorada.png)

## Comparación con una red feedforward (FNN)

Para comparar en igualdad de condiciones se usó una FNN de tamaño similar. Como la red densa exige entrada fija, se toma la longitud máxima (**20**), se rellena con ceros y se aplana: `20 × 58 = 1.160` entradas. Arquitectura: dos capas de 128 con ReLU y dropout 0.3, salida 14, Adam lr = 0.001, batch 32 y 30 épocas.

| Modelo | Parámetros | Accuracy | F1 | Tiempo |
|---|---:|---:|---:|---:|
| RNN mejorada | 150.542 | **0.8378** | **0.8313** | 134,0 s |
| FNN | 166.926 | 0.8256 | 0.8177 | 53,8 s |

La RNN gana **+1,2 puntos** de accuracy y **+1,4** de F1 con un **10 % menos de parámetros**; la FNN es **2,5× más rápida** y queda cerca porque los nombres son cortos y el sufijo cae en posiciones fijas.

![Comparativa de pérdida RNN vs FNN](figs/PredictingNames/comparativa_loss_rnn_fnn.png)

![Matriz de confusión de la FNN](figs/PredictingNames/matriz_confusion_fnn.png)

## Conclusiones

- La RNN a nivel de carácter funciona bien: **83,8 %** frente al **47,7 %** de predecir siempre Russian.
- La mejora de ingeniería más rentable es el **packing**: ~93 % menos tiempo sin perder calidad (batch 32 reproduce la accuracy del original 8,5× más rápido).
- En hiperparámetros solo hay efectos claros en **batch 32** y en **no truncar**; hidden y lr son ruido con un solo seed.
- La ganancia de calidad viene de la **arquitectura** (bidireccional + 2 capas + dropout + Adam): **+3,7 puntos** sobre el original.
- Las confusiones reflejan **similitud lingüística + desbalanceo** (Czech/Polish, Spanish/Italian, English/Irish, Dutch/German, Chinese/Japanese); las clases pequeñas casi nunca ganan.
- La FNN queda cerca (**82,6 %**) y es más rápida, pero la RNN es preferible para longitud variable y contexto posicional.
- **Limitaciones:** se usa test para elegir hiperparámetros y evaluar (sesgo optimista; faltaría validación), un solo seed y sin tratar el desbalanceo (loss ponderada u oversampling mejorarían Polish/Irish/Greek).
