# Lab 2 — Predicción del siguiente carácter con una Vanilla RNN

Resumen de los experimentos y resultados del cuaderno `Lab2_RNN_Next_Character.ipynb`.

## Objetivo y datos

Predecir el siguiente carácter del texto *The Time Machine*. El texto se pasa a minúsculas conservando `a-z` y el espacio; el resto se reemplaza por `<unk>`. El vocabulario final queda en **29 símbolos** y se usan ventanas deslizantes de **20 caracteres** (`seq_length = 20`, `future_steps = 1`).

Split fijo 30/10/60 del texto:

| Conjunto | Caracteres |
|---|---:|
| Train (30 %) | 64.335 |
| Validación (10 %) | 21.445 |
| Test (60 %) | 128.671 |
| **Total** | **214.451** |

## Modelo base

Arquitectura: `nn.Embedding(V, V)` (no es un one-hot puro) → `nn.RNN` con ReLU → dropout 0.5 → capa lineal. Entrenamiento **full-batch** (el `batch_size = 32` se define pero no se usa), Adam (lr = 0.01), 10 épocas, inicialización Xavier, recorte de gradiente 1.0 y `patience = 10` (nunca se dispara). Solo se ejecutan **10 actualizaciones de pesos** en total.

| Hidden | Accuracy en test |
|---:|---:|
| 2 | 5,03 % |
| 4 | 12,77 % |
| 8 | 20,83 % |
| 16 | 22,07 % |
| 32 | 35,14 % |
| 64 | 36,75 % |

Las redes pequeñas tienen capacidad muy limitada; el rendimiento sube hasta H = 32 y se estanca en torno al **35–37 %** por falta de actualizaciones de pesos.

![Accuracy en test vs tamaño oculto (modelo base)](figs/Next_Character/accuracy_vs_hidden_original.png)

## Mejoras implementadas

- **One-hot puro**: matriz identidad congelada (`nn.Embedding.from_pretrained(torch.eye(V), freeze=True)`).
- **Mini-batches**: `batch_size = 128` con `shuffle=True`, pasando de 10 actualizaciones totales a **~503 por época**.
- **Activación tanh** para acotar los estados ocultos en `[-1, 1]`.
- **Inicialización ortogonal** en los pesos recurrentes (`weight_hh`).
- **Hiperparámetros**: `hidden_sizes = [64, 128, 256]`, lr = 0.002, dropout = 0.2, 20 épocas y `patience = 5`.

| Hidden | Accuracy | Test Loss | Perplejidad | Tiempo |
|---:|---:|---:|---:|---:|
| 64 | 50,08 % | 1.6726 | 5,33 | 54,59 s |
| 128 | **52,17 %** | 1.6043 | **4,97** | 30,30 s |
| 256 | 52,27 % | 1.6050 | 4,98 | 52,95 s |

Con H = 64 la precisión sube de **36,75 % a 50,08 % (+13,33 puntos)**. H = 256 apenas aporta **+0,10 %** de precisión (con perplejidad +0,01) a costa de tardar un **75 % más** y empezar a sobreajustar; por eso se elige **H = 128** como mejor relación generalización/coste.

![Accuracy en test vs tamaño oculto (modelo mejorado)](figs/Next_Character/accuracy_vs_hidden_mejorada.png)

![Train vs Val Loss para H = 64, 128 y 256](figs/Next_Character/train_val_loss_mejorada.png)

## Experimento final: 20 ejecuciones independientes (H = 128)

Se repitió el entrenamiento 20 veces cambiando la semilla (pesos y barajado distintos).

| Métrica | Valor |
|---|---:|
| Accuracy media | **52,12 %** |
| Desviación estándar | **± 0,20 %** |
| Rango observado | 51,72 % – 52,56 % |
| Test Loss media | 1.6092 ± 0.0055 |
| Perplejidad media | 5.00 ± 0.03 |
| Tiempo total (20 ejecuciones) | 485,02 s |

La variabilidad tan baja indica que la configuración es **robusta** frente a la inicialización aleatoria y el barajado de lotes.

![Curva de aprendizaje media ± std (20 ejecuciones, H = 128)](figs/Next_Character/curva_aprendizaje_20_runs.png)

## Perplejidad

La perplejidad se calcula como `PPL = exp(L_test)`. El modelo optimizado obtiene **5.00 ± 0.03**, frente a:

- **29** de una predicción aleatoria uniforme sobre los 29 caracteres.
- **≈ 8.8** del modelo original con H = 64.

Es decir, el modelo reduce la incertidumbre media a elegir entre apenas **5 caracteres candidatos** en cada paso.

## Conclusiones

- **Mejora global**: la precisión en test pasa del **36,75 %** del modelo original (H = 64) a **52,12 % ± 0,20 %** en 20 ejecuciones (H = 128), con perplejidad **5.00 ± 0.03**.
- **Mini-batch vs full-batch**: fue el factor más determinante. Sustituir las 10 actualizaciones del full-batch por mini-batches (batch 128, lr = 0.002) elevó la precisión en H = 64 hasta el **50,08 % (+13,33 puntos)**.
- **Estabilidad (tanh + init ortogonal)**: evitó el desvanecimiento/explosión del gradiente en los 20 pasos y produjo curvas suaves con variabilidad mínima entre semillas.
- **Capacidad oculta y overfitting**: H ≤ 32 es insuficiente; **H = 128** ofrece el mejor compromiso con dropout 0.2 y early stopping (patience 5). H = 256 apenas suma +0,10 % a costa de un 75 % más de tiempo.
- **Límite de la arquitectura**: el techo en torno al **52–53 %** refleja la dificultad de una Vanilla RNN (entrenada con solo el 30 % del libro) para retener dependencias a largo plazo; arquitecturas con puertas como LSTM o GRU podrían mejorar.
