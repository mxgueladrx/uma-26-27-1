# Práctica 6 - Parte 2
## Pregunta 3

![[Pasted image 20261211165747.png]]

* **Resultado obtenido:** `5.46 l/h` (para Temperatura = 60 ºC).
* **Razonamiento y comparación:** Al resolverlo a mano, una temperatura de 60 ºC activa *presión baja* (0.7) y *presión elevada* (0.3), que generan *combustible grande* (0.7) y *pequeño* (0.3), dando un primer máximo teórico de **5.4 l/h**. En QtFuzzyLite (encadenamiento simulado), al defuzzificar `Presión` antes de la segunda etapa desaparece la rama secundaria de *combustible pequeño* (0.3), pero el resultado final prácticamente coincide (salvo el redondeo por discretización a **5.46 l/h**) porque `SmallestOfMaximum` solo depende del pico dominante (0.7).

## Pregunta 4

![[Pasted image 20261214190945.png]]

* **Resultado obtenido:** `4.5` (para Nivel de ruido = 5.5 y Temperatura = 50 ºC).
* **Razonamiento y comparación:** Para estas entradas, la regla dominante (*ruido bajo* $\rightarrow$ *velocidad alta*) tiene grado 0.75 (frente a 0.25 de las otras dos). A mano (encadenamiento real), ese 0.75 se propaga hasta `Fuerza de frenado` (*alta*), recortando la salida en $[3.75, 5]$ y dando una media de máximos de **4.375**. En QtFuzzyLite (encadenamiento simulado), al defuzzificar primero `Velocidad` con `MOM` se obtiene 70 rpm, valor que en la segunda etapa tiene pertenencia plena ($\mu = 1.0$) en *velocidad alta* y dispara la fuerza de frenado al máximo en $[4, 5]$, elevando el resultado a **4.5**.

## Pregunta 5

![[Pasted image 20261214200708.png]]

![[Pasted image 20261214200712.png]]

![[Pasted image 20261214194219.png]]

* **Resultado obtenido:** `2.5 millones` (frente a los `5 millones` obtenidos a mano).
* **Razonamiento y comparación:** Los resultados son diferentes debido al **encadenamiento simulado** de QtFuzzyLite 4.0. En el software, la primera etapa defuzzifica `Calificación_crediticia` con `MOM` en el punto medio de $[40, 60]$, obteniendo un valor nítido de 50 puntos. Al introducir 50 puntos como entrada nítida en la segunda etapa, se pierde la activación parcial de *riesgo normal* (0.25 pasa a 0) y *riesgo aceptable* pasa de tener grado 0.5 a tener certeza plena ($\mu(50) = 1.0$). Como consecuencia, R4 recorta *cupo bajo* a altura 1.0 en lugar de 0.5, reduciendo la meseta máxima del intervalo $[0, 10]$ al intervalo $[0, 5]$, cuya media de máximos pasa a ser **2.5 millones**.