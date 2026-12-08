# NLP
**Natural Language Processing (NLP)**: aplicación de técnicas computacionales al análisis y síntesis del lenguaje natural y el habla.

**Predicción de series temporales**: proceso de utilizar datos históricos para construir un modelo que prediga valores futuros.

Las secuencias presentan muestras correlacionadas, por lo que hay que modelar esas dependencias. No se requiere independencia ni estacionariedad, sino que las secuencias se muestreen de una distribución subyacente fija.

---

**Modelos autorregresivos**: Modelos que regresan el valor de una señal sobre valores previos a la misma. El objetivo es conocer la distribución de probabilidad condicional: $$P(x_t \mid x_{t-1},\dots,x_1)$$
Se estima el valor esperado: $$\mathbb{E}[(x_t\mid x_{t-1},\dots,x_1)]$$
El número de entradas varía con $t$, por lo que cada ejemplo tendría un número distinto de características. Se usa una longitud de ventana $\tau$ usando solo $\tau$ valores anteriores como entrada y estimar el siguiente. 
- Obtener $c$ y $\phi_1$: $$\min_{c, \phi_1} \sum_{t=2}^{T} (Y_t - (c + \phi_1 Y_{t-1}))^2$$
- Predecir: $$\hat{Y}_{t+1}=c+\phi_1Y_t$$
---

**Modelos de Markov**: cuando podemos descartar la historia más allá de los $\tau$ pasos anteriores sin pérdida de poder predictivo, la secuencia satisface una condición de Markov.

Factorización de la probabilidad conjunta bajo condición de Markov de primer orden ($\tau = 1$): $$P(x_1, \dots, x_T) = P(x_1) \prod_{t=2}^{T} P(x_t \mid x_{t-1})$$
- **One-step-ahead prediction** (a 1 paso): predice el siguiente valor utilizando las $\tau$ observaciones reales anteriores.
- **k-step-ahead prediction** (a $k$ pasos, p. ej., 4, 16, 64 pasos): utiliza las propias predicciones anteriores del modelo como entradas para predecir pasos futuros sucesivos.