**Estudiar las técnicas de modelado de sistemas y aplicarlas a PIERO. En este hito se pretende obtener el modelo de los motores de PIERO:**
**Teórica a partir de las especificaciones determinando las ecuaciones diferenciales y su programación con Simulink:**
 1.  ¿Para qué van a servir las ecuaciones diferenciales?

Para relacionar unas variables de entrada con unas de salida.

2. ¿Cuáles son las ecuaciones que rigen el comportamiento del sistema a crear de PIERO?


La ecuación eléctrica (Leyes de Kirchhoff) 

$$
L \frac{di}{dt} = -Ri + V - e \implies \frac{di}{dt} = \frac{1}{L} \left( -Ri + V - k \frac{d\theta}{dt} \right), \quad \text{debido a que} \, e = k \frac{d\theta}{dt}
$$






La ecuación mecánica (Leyes de Newton)

$$
J \frac{d^2\theta}{dt^2} = T - b \frac{d\theta}{dt} \implies \frac{d^2\theta}{dt^2} = \frac{1}{J} \left( k i - b \frac{d\theta}{dt} \right), \quad \text{debido a que} \, T = k i
$$



3. ¿Cuales son las especificaciones del motor EMG 30?


