1. Entrenamos una Vanilla RNN con dos configuraciones: en el caso A usamos una longitud de secuencia de T = 32 sin truncamiento, mientras que en el caso B usamos T = 32 con truncamiento cada 16 pasos. ¿Cuál es la principal diferencia entre ambas configuraciones?
	- ***a. En A el gradiente se propaga a través de los 32 pasos mientras que en B se limita a fragmentos de 16 pasos conservando el estado oculto entre ellos.***
	- b. En A el estado oculto se reinicializa cada 32 pasos, mientras que en B se conserva durante los 16 pasos de cada fragmento.
	- c. En A se conserva el estado oculto durante los 32 pasos, mientras que en B se reinicializa cada 16 pasos, perdiendo el contexto anterior.
2. Una vez entrenado GloVe, ¿por qué dos palabras semánticamente relacionadas suelen presentar vectores próximos en el espacio de embeddings?
	- a. Porque GloVe asigna explícitamente vectores próximos a las palabras que pertenecen a la misma categoría semántica durante el entrenamiento.
	- b. Porque las palabras que comparten letras o subpalabras reciben representaciones similares mediante una función de similitud ortográfica.
	- ***c. Porque las palabras que aparecen en contextos similares tienden a desarrollar representaciones con patrones de coocurrencia semejantes.***
3. Durante el procesamiento de una secuencia de texto mediante una red RNN Vanilla, ¿qué información representa el estado oculto $h_t$?
	- a. Una representación de los parámetros aprendidos durante el entrenamiento que se modifica al incorporar cada nuevo token de la secuencia. 
	- ***b. Una representación contextual que se actualiza en cada paso temporal y resume información de la entrada actual y de las entradas anteriores de la secuencia.*** 
	- c. Una representación global de los patrones temporales aprendidos a partir de todas las secuencias del conjunto de entrenamiento.
4. En una red LSTM, ¿cómo interviene la compuerta de salida $o_t$ en la obtención del estado oculto $h_t$ a partir del estado de memoria $C_t$?
	- a. Combina el estado de memoria con el estado oculto anterior para calcular el contenido candidato que se incorpora a la memoria. 
	- ***b. Filtra la información del estado de memoria, controlando qué componentes contribuyen al estado oculto del instante actual.*** 
	- c. Determina qué componentes del estado de memoria se conservan para actualizar directamente el estado de memoria del siguiente instante temporal.
5. Una red RNN-Vanilla se entrena utilizando múltiples secuencias de texto. ¿Qué función desempeña la matriz de pesos recurrentes $W_{hh}$?
	- a. Almacenar el contexto acumulado de cada secuencia y actualizarlo al procesar cada nuevo elemento de entrada. 
	- ***b. Aprender parámetros compartidos que permiten transformar el estado oculto anterior al calcular el nuevo estado oculto.*** 
	- c. Mantener una representación independiente de los patrones temporales aprendidos para cada secuencia del conjunto de entrenamiento.
6. ¿Cómo se construye la representación inicial de cada token en BERT antes de introducirla en las capas Transformer? 
	- a. Multiplicando los embeddings del token, de su posición y del tipo de segmento al que pertenece. 
	- b. Concatenando los embeddings del token, de su posición y del tipo de segmento al que pertenece. 
	- ***c. Sumando los embeddings del token, de su posición y del tipo de segmento al que pertenece.***
7. Si mantenemos constantes las dimensiones de entrada y del estado oculto, ¿por qué una GRU suele tener menos parámetros que una LSTM? 
	- ***a. Porque utiliza dos compuertas en lugar de tres y no necesita mantener un estado de memoria independiente del estado oculto.*** 
	- b. Porque utiliza dos estados ocultos de menor dimensión y elimina las matrices de pesos asociadas a las entradas. 
	- c. Porque utiliza una única compuerta en lugar de tres y comparte todos los pesos entre las distintas conexiones recurrentes.
8. En GloVe, ¿qué papel desempeña la función de ponderación $f(X_{ij})$ en la función de pérdida?
	- ***a. Reduce la influencia de las coocurrencias muy frecuentes y evita que las coocurrencias extremadamente raras dominen el entrenamiento.*** 
	- b. Asigna el mismo peso a todas las coocurrencias independientemente de su frecuencia, para evitar sesgos asociados al tamaño del corpus. 
	- c. Incrementa la influencia de las coocurrencias muy frecuentes y elimina las coocurrencias raras para simplificar el entrenamiento.
9. ¿Cuál es la diferencia fundamental entre los modelos latentes autorregresivos y los modelos latentes autorregresivos en la generación de secuencias? 
	- a. Los modelos autorregresivos generan todos los elementos simultáneamente mediante atención, mientras que los latentes autorregresivos generan variables latentes independientes que no dependen de las anteriores. 
	- ***b. Los modelos autorregresivos predicen directamente cada elemento condicionado a los anteriores mientras que los latentes autorregresivos predicen variables latentes sucesivas que posteriormente se transforman en la secuencia observable mediante decodificación.*** 
	- c. Los modelos autorregresivos predicen cada elemento a partir de una representación latente global, mientras que los latentes autorregresivos predicen directamente los elementos observados sin recurrir a una representación intermedia.
10. En una LSTM, ¿qué ocurre cuando la compuerta de olvido $f_t$ toma valores próximos a cero para determinados componentes del estado de memoria? 
	- ***a. Se reduce la contribución de las componentes correspondientes de la memoria anterior $C_{t-1}$ al nuevo estado de memoria.***
	- b. Se bloquea completamente la entrada de nueva información, impidiendo que la compuerta de entrada $i_t$ actualice el estado de memoria.
	- c. Se reduce la contribución de las componentes del estado oculto anterior $h_{t-1}$ a la salida de la red.
11. Si aumentamos el tamaño de la ventana utilizada para construir la matriz de coocurrencias de GloVe, ¿qué efecto podemos esperar? 
	- a. Se incorporan exclusivamente relaciones entre palabras consecutivas, favoreciendo la captura de dependencias sintácticas locales. 
	- ***b. Se incorporan relaciones entre palabras más alejadas, pudiendo favorecer la captura de asociaciones semánticas más globales.*** 
	- c. Se reduce el número de pares de palabras consideradas, favoreciendo que el modelo aprenda exclusivamente relaciones semánticas directas.
12. En una Vanilla RNN que utiliza la función de activación ReLU, ¿qué característica de la inicialización He (He Initialization) la hace adecuada para esta arquitectura? 
	- ***a. Escala los pesos en función del número de conexiones de entrada (fun-in), ayudando a mantener la varianza de las activaciones y los gradientes durante el entrenamiento.*** 
	- b. Inicializa la matriz de pesos recurrentes como una matriz ortogonal, ayudando a preservar la norma de los gradientes durante la retropropagación a través del tiempo. 
	- c. Escala los pesos en función del número de conexiones de entrada y salida (fun-in y fun-out), manteniendo la varianza de las señales para funciones de activación simétricas como tanh.
13. En una red LSTM, ¿cómo contribuyen conjuntamente las compuertas de olvido $f_t$ y de entrada $i_t$ a la actualización del estado de memoria $C_t$?
	- a. La compuerta de olvido determina qué información nueva se incorpora mientras que la compuerta de entrada controla qué información anterior se conserva. 
	- ***b. La compuesta de olvido controla qué información anterior se conserva, mientras que la compuerta de entrada determina qué información nueva se incorpora a la memoria.*** 
	- c. Ambas compuertas controlan conjuntamente la información que se transmite al estado oculto, sin modificar directamente el estado de memoria.
14. En el contexto de los modelos de lenguaje, ¿cuál de las siguientes afirmaciones describe correctamente la definición de un token? 
	- a. Un token es una unidad básica de representación textual cuya granularidad depende del vocabulario de entrenamiento, pudiendo corresponder a caracteres, sílabas o fragmentos de frases. 
	- b. Un token es una unidad básica de representación textual y se corresponden con subpalabras. 
	- ***c. Un token es una unidad básica de representación textual cuya granularidad depende del método de tokenización, pudiendo corresponder a caracteres, palabras o fragmentos de palabras.***
15. ¿Qué característica distingue principalmente a BERT de los modelos de lenguaje autorregresivos tradicionales? 
	- ***a. BERT utiliza atención bidireccional, permitiendo que cada token incorpore información de los tokens anteriores y posteriores durante la codificación.*** 
	- b. BERT utiliza atención unidireccional, permitiendo que cada token incorpore información de los tokens anteriores, pero no de los posteriores. 
	- c. BERT utiliza dos redes Transformer independientes, una para procesar los tokens anteriores y otra para procesar los posteriores, combinando sus salidas.
16. En una red Seq2Seq con atención, si el codificador genera $T_x$ estados ocultos de dimensión $H$, ¿cuál es la dimensión del vector de contexto calculado en cada paso del decodificar mediante una suma ponderada? 
	- a. ***$H$, porque se obtiene una combinación lineal ponderada de los estados ocultos del codificador.*** 
	- b. $T_x \times H$ , porque se concatenan las representaciones del codificador ponderadas por los pesos de atención. 
	- c. $T_x$ , porque se obtiene un peso de atención para cada posición de la secuencia de entrada.
17. En una red RNN Vanilla utilizada para predecir el siguiente token de una secuencia, ¿qué papel desempeña el estado oculto $h_t$ en la generación de la salida?
	- a. Representa exclusivamente el token actual, mientras que la información de los token anteriores se incorpora directamente a la capa de salida 
	- b. Almacena directamente las probabilidades de los posibles siguientes tokens, que se normalizan mediante la matriz de pesos recurrentes. 
	- ***c. Proporciona una representación contextual que se transforma para obtener las probabilidades de los posibles siguientes tokens.***
18. En una LSTM, ¿qué diferencia fundamental existe entre el estado oculto $h_t$ y el estado de memoria $C_t$?
	- a. El estado oculto mantiene toda la información de la secuencia, mientras que el estado de memoria almacena exclusivamente la información necesaria para calcular la salida actual. 
	- ***b. El estado de memoria mantiene información a largo plazo mientras que el estado oculto representa información filtrada que se utiliza para generar la salida y actualizar la red.***
	- c. El estado de memoria contiene los parámetros aprendidos durante el entrenamiento, mientras que el estado oculto almacena los valores temporales calculados para cada secuencia.
19. Durante el preentrenamiento de BERT mediante MLM, ¿qué afirmación describe correctamente el tratamiento de los tokens seleccionados para predicción? 
	- a. Los tokens seleccionados se eliminan de la secuencia, y el modelo aprende a reconstruirlos utilizando las posiciones restantes. 
	- b. Todos los token seleccionados se sustituyen necesariamente por \[MASK], y el modelo aprende a reconstruirlos a partir del contexto. 
	- ***c. Los tokens seleccionados pueden sustituirse por \[MASK], por otros tokens aleatorios o mantenerse sin cambios aunque predicen siempre los originales.***
20. En una red RRN Vanilla, ¿cómo influye la longitud de secuencia T en el número de parámetros entrenables de la red? 
	- ***a. El número de parámetros permanece constante al variar T, porque los mismos pesos se comparten en todos los pasos temporales.*** 
	- b. El número de parámetros aumenta proporcionalmente con T, porque se utiliza una matriz de pesos recurrentes diferente en cada paso temporal. 
	- c. El número de parámetros aumenta con T únicamente en la capa de salida, porque se genera una predicción independiente en cada paso temporal.
