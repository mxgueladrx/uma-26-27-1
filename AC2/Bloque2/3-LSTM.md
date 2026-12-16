# 3. Long Short-Term Memory (LSTM) y GRU

## Motivación frente a Vanilla RNN
* Las RNN tradicionales dejan de aprender en secuencias largas porque las señales de error decaen exponencialmente durante la retropropagación (*vanishing gradient*).
* **LSTM** sustituye los nodos ocultos tradicionales por una **celda de memoria** (*memory cell*) que regula el flujo de información mediante compuertas.

## Arquitectura de la LSTM: Estados y Compuertas
La información fluye por **dos estados**:
* **Cell State ($C_t$)**: representa la **memoria a largo plazo**. Se actualiza mediante operaciones elemento a elemento, permitiendo conservar información durante muchos pasos.
* **Hidden State ($h_t$)**: representa la **memoria a corto plazo**; contiene información filtrada de la secuencia hasta el instante actual y se usa para generar la salida y actualizar la red.

Cada unidad utiliza **tres compuertas** (activación sigmoide, valores entre 0 y 1) y un **estado candidato** (activación $\tanh$):
1. **Forget Gate ($f_t$)**: decide qué información del *cell state* anterior ($C_{t-1}$) se conserva o se descarta.
	- Valores próximos a **0** reducen/olvidan esa componente de $C_{t-1}$ (sin bloquear la entrada de nueva información); valores próximos a **1** la conservan.
2. **Input Gate ($i_t$) + Candidate Cell State ($\tilde{C}_t$)**: deciden qué nueva información se incorpora a la memoria. La sigmoide ($i_t$) selecciona qué partes del vector candidato ($\tilde{C}_t$, generado con $\tanh$) se añaden al *cell state*.
	- *Actualización conjunta*: $C_t$ combina lo que deja pasar la *forget gate* de $C_{t-1}$ y lo que añade la *input gate*.
3. **Output Gate ($o_t$)**: filtra el *cell state* actualizado (pasado por $\tanh$) para controlar qué componentes contribuyen al **estado oculto actual ($h_t$)**.

## Entrenamiento y *Vanishing Gradient*
* **Entrenamiento**: se despliega en el tiempo y se entrena con **BPTT**, acumulando los gradientes de cada compuerta a lo largo de la secuencia y actualizando pesos con optimizadores como Adam o RMSprop.
* **Cómo mitiga el *vanishing gradient***: el *cell state* atraviesa la celda en línea recta con interacciones aditivas y multiplicativas elemento a elemento, evitando transformaciones repetidas con matrices de pesos en cada paso.
* **Matiz clave**: la LSTM **no garantiza** la ausencia total de *vanishing* o *exploding gradient*, pero facilita mucho el aprendizaje de dependencias a larga distancia.

## Variantes de LSTM
* **Deep / Multi-stack LSTM**: apila varias capas LSTM de forma que la salida de una alimenta a la siguiente.
* **Bidirectional LSTM**: combina una capa *forward* (contexto pasado) y otra *backward* (contexto futuro) para tareas que requieren ambos contextos simultáneamente.

## GRU (*Gated Recurrent Unit*) y comparación con LSTM
* **Simplificación**: fusiona el *cell state* y el *hidden state* en un **único estado oculto ($h_t$)** y usa **dos compuertas** en lugar de tres (más un estado candidato $\tilde{h}_t$):
	- **Update Gate ($z_t$)**: controla cuánta memoria anterior se conserva frente a cuánta información nueva se incorpora (valores altos favorecen información nueva; valores bajos preservan la memoria previa).
	- **Reset Gate ($r_t$)**: filtra cuánto del estado oculto anterior ($h_{t-1}$) se tiene en cuenta al calcular el nuevo estado candidato.

| Característica | LSTM | GRU |
| :--- | :--- | :--- |
| **Estados** | Dos ($C_t$ y $h_t$) | Uno ($h_t$) |
| **Compuertas** | Tres (*forget, input, output*) | Dos (*update, reset*) |
| **Parámetros y coste** | Más parámetros, entrena más lento y usa más memoria | **Menos parámetros** (2 compuertas y 1 estado), más rápida y ligera |
| **Cuándo elegirla** | Datasets grandes, secuencias muy largas o cuando el control fino de memoria es crítico | Datasets más pequeños, recursos limitados o como primera opción práctica (rendimiento similar a menor coste) |