# Práctica 6 - Parte 1
## Pregunta 1

![[Pasted image 20261214194633.png]]

* **Resultado obtenido:** `nan` (para Temperatura = 12, Humedad = 18).
* **Razonamiento y comparación:** El producto drástico exige que al menos una entrada tenga grado de pertenencia 1 para activarse:
  $$f(a, b) = \begin{cases} a & \text{si } b = 1 \\ b & \text{si } a = 1 \\ 0 & \text{en otro caso} \end{cases}$$
  Como ambas entradas caen en zonas de solapamiento ($0 < \mu < 1$), todas las reglas dan 0, no se genera área en *Variacion_temperatura* y el centroide calcula 0/0 = `nan`. En el tutorial sí daba un valor válido porque usaba `Minimum` y `Maximum`. Aquí lo adecuado sería configurar un **valor por defecto** (*Default Value*) en la salida.

![[Pasted image 20261214195504.png]]

* **Resultado obtenido:** `4.955` (para Temperatura = 12, Humedad = 8).
* **Razonamiento y comparación:** Al valer `Humedad` 1.0 en *MB*, se activan dos reglas que generan **dos triángulos escalados y separados** por un hueco vacío (a diferencia del tutorial, donde `Minimum` truncaba los triángulos dejando techos planos). En este caso lo correcto es usar **MOM** para quedarse con el pico del triángulo dominante sin caer en la zona vacía intermedia.

![[Pasted image 20261214195535.png]]

* **Resultado obtenido:** `8.849` (para Temperatura = 12, Humedad = 70).
* **Razonamiento y comparación:** Al valer `Humedad` 1.0 en *MA*, se generan **dos triángulos escalados y solapados**, donde la suma drástica eleva la zona de solape hasta 1. Como ambas etiquetas son adyacentes, lo correcto aquí es usar el **centroide** para ponderar ambos triángulos de forma continua.

## Pregunta 2

![[Pasted image 20261211163454.png|700]]

* **Resultado obtenido:** `190.25 ºC` (para un índice cromático de 6).
* **Razonamiento y comparación:** La regla dominante es *medio hechas* ($\mu = 1.0$, frente a 0.5 en las otras dos), lo que activa la etiqueta *media* en su meseta máxima $[190, 210]$. Con el primer valor máximo (`SmallestOfMaximum`), el resultado teórico exacto es **190 ºC**, mientras que QtFuzzyLite devuelve **190.25 ºC** debido a la discretización del universo de discurso (`Accuracy = 200`).