# 0. Introducción a NLP y Modelado de Secuencias

## Conceptos clave
* **NLP (*Natural Language Processing*)**: uso de técnicas computacionales, lingüística y *machine learning* para analizar y sintetizar lenguaje natural y habla.
* **Predicción de series temporales**: uso de datos históricos secuenciales para predecir valores futuros.

## Evolución de los modelos de secuencias
1. **RNN (Recurrencia)**: transmite la información mediante un estado oculto actualizado en cada paso. Mantiene el orden temporal, pero comprime todo el pasado en un único vector y sufre de **gradientes que desaparecen o explotan**, fallando en dependencias largas.
2. **LSTM y GRU**: añaden **compuertas** para decidir qué información conservar, actualizar o descartar, mejorando las dependencias a largo plazo. *Limitación*: el procesamiento sigue siendo secuencial.
3. **Seq2Seq con atención**: el decodificador ya no depende de un único vector resumen, sino que consulta dinámicamente distintos estados del codificador en cada paso.
4. **Transformer**: elimina la recurrencia y usa bloques de atención y redes *feed-forward*, permitiendo relacionar directamente cualquier posición de la secuencia con otra.

## Trabajo con secuencias y modelos autorregresivos
* **Datos secuenciales**: a diferencia de las imágenes, sus muestras están **correlacionadas** y el objetivo es modelar esas dependencias. No requieren independencia ni estacionariedad, solo proceder de una distribución subyacente fija.
* **Modelos autorregresivos**: predicen el valor actual de una señal a partir de sus valores previos (estimando su valor esperado).
* **Longitud de ventana ($\tau$)**: como el historial crece con el tiempo, se fija una ventana $\tau$ de valores previos para que todas las entradas tengan el mismo tamaño.
* **Autorregresivos vs. latentes autorregresivos**: los autorregresivos predicen directamente cada elemento a partir de los anteriores; los **latentes autorregresivos** predicen variables latentes sucesivas que luego se decodifican en la secuencia observable.
* **Condición de Markov (orden $\tau$)**: se cumple cuando descartar la historia anterior a los últimos $\tau$ pasos no reduce el poder predictivo. En **primer orden**, cada elemento depende solo del inmediatamente anterior.

## Predicción y evaluación
* **Predicción a 1 paso (*one-step-ahead*)**: predice el siguiente valor usando las observaciones **reales** anteriores.
* **Predicción a $k$ pasos (*k-step-ahead*)**: predice un horizonte futuro $k$ usando como entrada las **propias predicciones anteriores** del modelo.
* **Evaluación**: se mide el error (MAE o MSE) analizando cómo cambia al variar el tamaño de ventana $\tau$ o el horizonte $k$.