# Práctica 4 — Explorando embeddings GloVe

**Objetivo:** comprobar qué información semántica capturan los embeddings GloVe y cómo influye el tamaño (50, 100 y 300 dimensiones) al medir similitud entre palabras.

## Metodología

- Ficheros `glove.6B.{50,100,300}d.txt` de `../data`; todo ejecutado con el `.venv` del proyecto.
- 10 pares de palabras relacionadas y 10 no relacionadas.
- Para cada par se calcula:
  - **Similitud coseno:** mide el ángulo entre vectores y no depende de su escala.
  - **Producto escalar:** mide alineación y magnitud; una distancia podría definirse como su valor negativo.
- 4 analogías vectoriales para explorar la estructura semántica.

## Resultados

### Resumen medio

| Dimensión | Coseno rel. | Coseno no rel. | Diferencia | Dot rel. | Dot no rel. | Norma media |
|---:|---:|---:|---:|---:|---:|---:|
| 50d | 0.813 | 0.262 | 0.551 | 21.66 | 7.26 | 4.47 |
| 100d | 0.760 | 0.213 | 0.548 | 25.29 | 7.25 | 3.98 |
| 300d | 0.617 | 0.130 | 0.487 | 26.56 | 5.86 | 6.55 |

![Coseno medio por dimensión](figuras/coseno_medio.png)

![Producto escalar medio por dimensión](figuras/dot_medio.png)

![Norma L2 media de los vectores](figuras/normas.png)

### Mapa de similitud coseno por par

![Mapa de coseno por par y dimensión](figuras/mapa_coseno.png)

## Analogías

| Analogía | 50d | 100d | 300d |
|---|---|---|---|
| king − man + woman | king | king | king |
| paris − france + italy | rome | rome | rome |
| colder − cold + hot | colder | colder | hotter |
| madrid − spain + france | paris | paris | paris |

Acierto top-1: 50 % (50d), 50 % (100d) y 75 % (300d). Acierto top-5: 100 % en las tres dimensiones.

## Conclusiones

- **El coseno separa bien ambas categorías** en las tres dimensiones. La diferencia media entre relacionadas y no relacionadas se mantiene (~0.49–0.55), aunque los valores absolutos bajan al aumentar la dimensión.
- **El producto escalar no es comparable entre tamaños**: su magnitud depende de la norma de los vectores, que también cambia con la dimensión. Para comparar 50d/100d/300d es preferible el coseno o normalizar antes.
- **50d ya captura la estructura semántica básica** y es mucho más ligero. 300d no mejora de forma clara la similitud de pares; incluso produce cosenos absolutos más bajos.
- **Las analogías funcionan razonablemente**: top-5 perfecto y top-1 mejora en 300d. `king − man + woman` devuelve `king` y `queen` queda en segundo lugar, un comportamiento típico de GloVe 6B.
- Excepción no relacionada: `happy–table` obtiene 0.54 en 50d, probablemente por coocurrencia genérica; aun así queda por debajo de casi todos los pares relacionados.

**Conclusión general:** GloVe 50d es una opción eficiente y suficiente para tareas de similitud semántica; aumentar a 300d no garantiza mejores resultados y encarece el cálculo.
