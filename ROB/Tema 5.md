# Robot localization
## Introducción
Estimar la pose del robot a partir del entorno, medidas de sensores y movimientos de odometría.
- Estimación probabilística: distribución de probabilidad sobre las posibles poses.
- Estimación puntual: estima un único valor de la pose.

Problemas:
- Seguimiento de posición: pose aproximadamente conocida. El objetivo es actualizar la pose a medida que se mueve y corregirlo mediante los sensores.
- Localización global: la pose es desconocida, se encuentra en el mapa y hay que resolver múltiples ubicaciones.
- Robot secuestrado: el robot cree estar en una pose pero es incorrecta. Debe detectar el fallo y relocalizarse.

## Posicionamiento por Mínimos Cuadrados
Nos dan el mapa del entorno $m$ y las mediciones del sensor $z$, con ellos buscamos la pose del robot $x$.

### Mínimos Cuadrados Lineales
$$z_{m\times 1} = H_{m\times 3} · x_{3\times 1}$$
Siendo $m$ el número de ecuaciones y $n$ el número de incógnitas.
- $m=3$: $H$ invertible, solución directa $x=H^{-1}·z$
- $m \lt 3$: $H$ no invertible, infinitas soluciones, pose no observable.
- $m \gt 3$: sin solución exacta, se elige la pose $x$ que esté más cerca del error cuadrático mínimo. $$\hat{x} = (H^TH)^{-1}H^Tz$$
### Mínimos Cuadrados Ponderados
Si las mediciones no son fiables, se asigna una matriz de covarianza $Q$: $$\hat{x}=(H^TQ^{-1}H)^{-1}H^TQ^{-1}z \\ \Sigma_{\hat{x}}=(H^TQ^{-1}H)^{-1}$$
Siendo $\Sigma_{\hat{x}}$ la covarianza de la estimación.

Mínimos cuadrados es equivalente a la estimación de máxima verosimilitud ($\hat{x}_{\text{LS}} = \hat{x}_{\text{ML}}$). Si el error de las mediciones sigue una $N(0,Q)$, la verosimilitud para una gaussiana tiene la forma de una función cuadrática, y maximizarla es equivalente a minimizar el error cuadrático ponderado.

### Mínimos Cuadrados No Lineales
$$z=h(x) \\ \hat{x}=\arg\min_x \|z-h(x)\|^2 \\ h(x) = h(x_k+\delta)\approx h(x_k)+J_{h_k}·\delta \\ \delta =(J_h^TJ_h)^{-1}J_h^T·e$$
Siendo $J_{h_k}$ el jacobiano de $h$ en $x$. Para ponderados, se sigue el algoritmo:
- Suposición inicial de $\hat{x}$
- Evaluar la pose incremental $\delta = [\delta_x,\delta_y,\delta_\theta]^T$: $$\delta = (J_h^TQ^{-1}J_h)^{-1}J_h^TQ^{-1}(z-h(\hat{x}))$$
- $\hat{x} = \hat{x} + \delta$
- Repetir hasta que $\| \delta \|$ sea pequeño.

### Características
Necesita la observabilidad completa de la pose para una estimación. Si existe una solución (no iterativa), se encuentra el mínimo global.

## Registro de Mapas
Se registran un conjunto de puntos contra:
- Un mapa global (localización global de la observación).
- Un conjunto de puntos observados previamente (nos da su posición relativa, odometría).

### Puntos de referencia (landmarks)
Se conocen las correspondencias ($m, q$):
- Transformación del punto: $$x \oplus q_i = t + Rq_i = \begin{bmatrix} x + q_x \cos\theta - q_y \sin\theta \\ y + q_x \sin\theta + q_y \cos\theta \end{bmatrix}$$
- Error: $$E_i(R,t)=\|m_i-x\oplus q_i\|^2=\|m_i-(Rq_i+t)\|^2$$
### Puntos de escaneo (scan)
Correspondencias entre puntos desconocidos.
- Algoritmo ICP: repetir hasta convergencia:
	1. Para cada punto $q_i$, asociarlo al $m_j$ más cercano del otro conjunto.
	2. Se minimiza $E(R,t)=\sum^{n}_{i=1} \| m_j-Rq_i-t\|^2$
- Garantiza convergencia a un mínimo local.

## Filtrado Bayesiano
### Filtro de Kalman
Supera el problema de inobservabilidad del enfoque de mínimos cuadrados gracias a un modelo de como cambia el estado.
- Predicción: $$x_t=A_t·x_{t-1}+B_t·u_t+\epsilon_t$$
	- $A$ la matriz $n\times n$ que describe como evoluciona el estado $x$ de $t-1$ a $t$ sin orden de movimiento. 
	- $B$ la matriz $n\times l$ que describe como el comando de movimiento cambia el estado $x$ de $t-1$ a $t$. 
	- $\epsilon$ la covarianza del modelo de movimiento lineal.
- Corrección: $$z_t = C_t·x_t+\delta_t$$
	- $C$ la matriz $k\times n$ que describe como se relaciona el estado $x_t$ con una observación $z_t$.
	- $\delta$ la covarianza del modelo de medición lineal.

$$bel(x_t)=\eta ·p(z_t\mid x_t)· \int p(x_t\mid u_t, x_{t-1})· bel(x_{t-1})\ dx_{t-1}$$
- $bel(x_t)$: posterior $N(x_t; u_t, \Sigma_t)$
- $p(z_t\mid x_t)$: likelihood $N(z_t; C_t·x_t, Q_t)$
- $p(x_t\mid u_t, x_{t-1})· bel(x_{t-1})$: prior $N(x_t; \bar{\mu}_t, \bar{\Sigma}_t)$
	- $p(x_t\mid u_t, x_{t-1})$: $N(x_t; A_t·x_{t-1}+B_t·u_t, R_t)$
	- $bel(x_{t-1})$: $N(x_{t-1};\mu_{t-1},\Sigma_{t-1})$

Algoritmo:
- Predicción: $$\bar{\mu}_t=A_t·\mu_{t-1}+B_t·u_t \\ \bar{\Sigma}_t=A_t\Sigma_{t-1}A_t^T+R_t$$
- Corrección: $$K_t=\bar{\Sigma}_tC_t^T(C_t\bar{\Sigma}_tC_t^T+Q_t)^{-1} \\ \mu_t = \bar{\mu}_t+K_t(z_t-C_t\bar{\mu}_t) \\ \Sigma_t = (I-K_tC_t)\bar{\Sigma}_t$$
- Devolver: $\mu_t, \Sigma_t$

### KF extendido
Para modelos no lineales, hay que linealizarlos.
- Predicción: $$\bar{x}_t = x_{t-1}\oplus u_t \oplus e_t$$
- Corrección: $$z_t=k(x_t)+\delta_t$$
Hay que aplicar Taylor: $$\bar{x}_t\sim N(\bar{\mu}_t, \bar{\Sigma}_t)=N(\mu_{t-1}\oplus u_t, G_t\Sigma_{t-1}G_t^T+R_t)$$
Algoritmo:
- Predicción: $$\bar{\mu}_t = \mu_{t-1}\oplus u_t \\ \bar{\Sigma}_t=G_t\Sigma_{t-1}G_t^T+R_t$$
- Corrección: $$k_t=\bar{\Sigma}_tH_t^T(H_t\bar{\Sigma}_tH_t^T + Q_t)^{-1} \\ \mu_t = \bar{\mu}_t + K_t(z_t-h(\bar{\mu}_t)) \\ \Sigma_t=(I-K_tH_t)\bar{\Sigma}_t$$
- Devolver: $\mu_t, \Sigma_t$

Siendo $G_t$ y $H_t$ los jacobianos: $$G_t \left. \frac{\partial g(x,u_t)}{\partial x} \right|_{x=\mu_{t-1}} \\ H_t \left. \frac{\partial h(x)}{\partial x} \right|_{x=\bar{\mu_{t}}}$$
### Filtro de partículas
Implementa filtro bayesiano recursivo mediante muestreo Monte Carlo. Representa la densidad posterior mediante un conjunto de $k$ muestras aleatorias. La pose del robot sigue la distribución dada por las muestras.

![[Pasted image 20261128143626.png]]

- Predicción: $$x_t=g(u_t, x_{t-1})$$
	Las partículas $x_t^{[i]}$ representa los estados posibles del sistema. Cada peso asociado $w_t^{[i]}$ es la probabilidad relativa de esa partícula dado el estado actual. Cada partícula se mueve segín el modelo de transición de estado que incluye $u_t$ y el ruido.
- Corrección: las partículas con mayor concordancia con la observación obtendrá un peso mayor.
- Remuestreo: las partículas con alto peso se replican, y las de bajo peso se descartan
	![[Pasted image 20261128144259.png]]

Ventajas: modela cualquier distribución y es sencillo.
Desventajas: no es tan precisa, tiene problemas de degeneración y es costoso.