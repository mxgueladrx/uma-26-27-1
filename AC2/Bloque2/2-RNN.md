# 2. Redes Neuronales Recurrentes (RNN)

## Arquitectura básica y flujo de información
* **RNN vs. FFNN**: las redes *feedforward* procesan toda la entrada a la vez; las **RNN** procesan secuencias paso a paso guardando información en una memoria interna llamada **estado oculto ($h_t$)**.
* **Estado oculto ($h_t$)**: representación contextual que se actualiza en cada paso temporal resumiendo la entrada actual y las anteriores. Para predecir el siguiente token, se transforma para obtener las probabilidades de salida.
* **Matrices de pesos compartidas**:
	-  **$W_{xh}$**: conecta la entrada con la capa oculta.
	* **$W_{hh}$**: conexión recurrente que transforma el estado oculto anterior ($h_{t-1}$) para calcular el nuevo estado oculto.
	* **$W_{hq}$**: transforma el estado oculto actual para generar la salida.
* **Despliegue (*unfolding*) y parámetros**: al desplegar la RNN en el tiempo se comporta como una FFNN que **comparte los mismos pesos en todos los pasos temporales**. Por ello, **el número de parámetros entrenables permanece constante aunque varíe la longitud de secuencia $T$**.

## Funciones de activación
* **Capa oculta**:
	* **$\tanh$**: estándar en la arquitectura clásica.
    * **Sigmoide**: sufre en mayor medida el desvanecimiento del gradiente (*vanishing gradient*).
    * **ReLU**: alternativa más reciente para facilitar el aprendizaje.
* **Capa de salida (Softmax)**: convierte las puntuaciones brutas en una distribución de probabilidades sobre las posibles clases/tokens (suman 1).

## Entrenamiento: BPTT y estabilidad de gradientes
* **BPTT (*Backpropagation Through Time*)**: aplica la regla de la cadena hacia atrás a través de la red desplegada, sumando el gradiente de cada parámetro en todos los pasos temporales.
* **Problemas en secuencias largas**: multiplicar gradientes a través de muchos pasos provoca **desvanecimiento de gradientes (*vanishing gradients*)** (impide aprender dependencias lejanas) o **explosión de gradientes (*exploding gradients*)** (actualizaciones enormes que hacen diverger el entrenamiento).
* **Truncated BPTT** (evita *vanishing gradients* y alto coste):
	* Divide la secuencia en fragmentos cortos y propaga el gradiente **solo dentro de cada fragmento**, desconectando el grafo de gradientes entre fragmentos pero **conservando el estado oculto** de uno a otro.
	* Frente al *full BPTT*, evita el consumo masivo de memoria, el entrenamiento lento y gradientes extremos.
* **Gradient Clipping** (evita *exploding gradients*):
	* Limita la magnitud (norma) de los gradientes cuando superan un umbral, **manteniendo intacta su dirección original**. Evita tener que usar un *learning rate* extremadamente pequeño y limita la influencia excesiva de un *minibatch*.

## Hiperparámetros y optimización
* **Sequence length ($T$)**: determina hasta dónde se propagan los gradientes en el tiempo. *Demasiado larga* → inestabilidad y fallo en dependencias lejanas; *demasiado corta* → contexto limitado a lo inmediato.
* **Batch size**: número de secuencias independientes que contribuyen a cada actualización de pesos.
* **Hidden size**: número de unidades ocultas (hiperparámetro clave de capacidad).
* **Mejoras habituales**: usar conjuntos train/val/test con **early stopping** y **patience**, aplicar **dropout** contra el *overfitting*, o cambiar la función de activación (ej. $\tanh \rightarrow \text{ReLU}$).

## Inicialización de pesos
* **Small Random**: valores aleatorios pequeños; rompe la simetría entre neuronas y evita la saturación inicial, pero es poco eficaz para dependencias largas.
* **Xavier / Glorot**: escala los pesos según las conexiones de **entrada y salida (*fan-in* y *fan-out*)**. Mantiene la varianza estable y es adecuada para activaciones simétricas (**$\tanh$** y **sigmoide**).
* **He**: escala los pesos solo según las conexiones de **entrada (*fan-in*)**. Preferida para **ReLU** porque evita neuronas muertas (*dying ReLU*), aunque puede seguir requiriendo *gradient clipping*.
* **Orthogonal**: inicializa la matriz de pesos recurrentes como una matriz ortogonal para **preservar la norma de los gradientes** durante BPTT, facilitando el aprendizaje de dependencias a largo plazo.

## Limitaciones, *Smoothness* y *Robustness*
* **Limitaciones**: por el *vanishing gradient*, las Vanilla RNN funcionan bien en secuencias cortas (sintaxis local), pero pierden coherencia en contextos largos; por eso fueron sustituidas por **LSTM** y **GRU**.
* **Smoothness (Suavidad)**: propiedad de la función aprendida por la que pequeños cambios en la entrada producen solo cambios pequeños y proporcionales en la salida (sin saltos bruscos).
* **Robustness (Robustez)**: capacidad del modelo de mantener un rendimiento estable ante ruido o pequeñas variaciones en la entrada. Se busca *smoothness* durante el entrenamiento para conseguir *robustness* en despliegue.