[![Open in MATLAB Online](https://www.mathworks.com/images/responsive/global/open-in-matlab-online.svg)](https://matlab.mathworks.com/open/github/v1?repo=oscarAMS95/MMProyectoFinal)

# Proyecto Final — Análisis e interpretación de un modelo matemático de resistencia a antibióticos obtenido mediante regresión simbólica

Repositorio académico de la asignatura **Modelado Matemático**, correspondiente a la **Maestría en Ciencias de la Ingeniería** del Tecnológico Nacional de México / Instituto Tecnológico de Tijuana. El proyecto integra preprocesamiento de datos experimentales, identificación de un sistema de ecuaciones diferenciales mediante **regresión simbólica (Eureqa)**, estimación de parámetros por **mínimos cuadrados no lineales**, análisis de **equilibrios y estabilidad local**, y experimentación *in silico* en MATLAB.

El caso de estudio es una **población bacteriana heterogénea expuesta a un antibiótico en presencia de biopelícula**: bacterias resistentes, bacterias sensibles y biomasa de biopelícula. A partir de 14 mediciones de cada variable se obtiene un modelo de tres EDOs no lineales cuyo único equilibrio estable con sentido biológico corresponde a la **dominancia de bacterias resistentes protegidas por una biopelícula madura**, en concordancia con el estado final observado en los datos.

**Docente:** Dr. Paul Antonio Valle Trujillo  
**Departamento:** Ingeniería Eléctrica y Electrónica  
**Institución:** Tecnológico Nacional de México / Instituto Tecnológico de Tijuana  
**Asignatura:** Modelado Matemático  
**Programa:** Maestría en Ciencias de la Ingeniería  
**Alumno:** Oscar Augusto Martinez Salinas - M25210052 - m25210052@tectijuana.edu.mx

---

<a id="contenido"></a>
## Contenido

1. [Resumen](#resumen)
2. [Objetivos](#objetivos)
3. [Sistema biológico y variables de estado](#sistema)
4. [Datos experimentales y preprocesamiento](#datos)
5. [Modelo matemático](#modelo)
6. [Estimación de parámetros](#ajuste)
7. [Análisis matemático](#analisis)
8. [Cálculo simbólico y numérico de equilibrios](#equilibrios)
9. [Experimentación *in silico*](#simulaciones)
10. [Interpretación biológica y limitaciones](#interpretacion)
11. [Flujo de trabajo computacional](#flujo)
12. [Secciones del cuaderno MATLAB](#actividades)
13. [Funciones auxiliares](#funciones)
14. [Estructura del repositorio](#estructura)
15. [Requisitos](#requisitos)
16. [Reproducibilidad](#reproducibilidad)
17. [Referencias](#referencias)
18. [Licencia y cita](#licencia)
19. [Uso académico](#uso)

---

<a id="resumen"></a>
## Resumen

Este proyecto analiza un sistema de tres ecuaciones diferenciales ordinarias no lineales, identificado mediante regresión simbólica, que describe la dinámica de bacterias resistentes, bacterias sensibles y biomasa de biopelícula bajo tratamiento antibiótico. Los datos experimentales se **suavizan** y **normalizan**, y los parámetros del modelo se estiman con `fitnlm`, obteniendo un ajuste con $R^2_{a}=0.999$ y todos los parámetros estadísticamente significativos.

El análisis matemático establece la **positividad** de las soluciones, calcula los **equilibrios del sistema en forma cerrada** (tres en la frontera del octante no negativo y dos interiores dados por una ecuación cuadrática) y determina su **estabilidad asintótica local** mediante la matriz Jacobiana. El equilibrio $E_3=\left(\frac{p_2p_7}{p_3p_9},\ 0,\ \frac{p_3}{p_2}\right)$, que representa la **extinción de las bacterias sensibles y la coexistencia de resistentes y biopelícula**, es el único equilibrio estable, y se obtiene una **condición analítica** para su estabilidad. Las simulaciones numéricas confirman la convergencia de las trayectorias a este equilibrio.

**Palabras clave:** biopelícula; equilibrios; estabilidad local; Eureqa; regresión simbólica; resistencia a antibióticos; sistema no lineal.

[Volver al contenido](#contenido)

---

<a id="objetivos"></a>
## Objetivos

### Objetivo general

Obtener, analizar e interpretar un modelo matemático de resistencia a antibióticos identificado mediante regresión simbólica a partir de datos experimentales, y establecer las propiedades de sus equilibrios y su estabilidad local.

### Objetivos específicos

- Preprocesar los datos experimentales mediante suavizado y normalización.
- Identificar un sistema de tres EDOs mediante regresión simbólica con Eureqa.
- Estimar los parámetros del modelo y evaluar la bondad de ajuste con bioestadísticos.
- Establecer la positividad e invariancia del octante no negativo.
- Calcular los equilibrios del sistema de forma simbólica y numérica.
- Analizar la estabilidad asintótica local mediante la matriz Jacobiana.
- Verificar numéricamente la convergencia al equilibrio estable.
- Interpretar biológicamente los términos del modelo y discutir sus limitaciones.

[Volver al contenido](#contenido)

---

<a id="sistema"></a>
## Sistema biológico y variables de estado

En una infección bacteriana tratada con antibiótico coexisten **bacterias sensibles**, susceptibles a la acción del fármaco, y **bacterias resistentes**, que lo toleran, a menudo con un costo biológico asociado. La presión selectiva del tratamiento reduce a las sensibles y favorece a las resistentes. La resistencia también puede propagarse por **transferencia horizontal de genes** (conjugación de plásmidos). Además, las bacterias producen una **biopelícula**: una matriz polimérica extracelular que modifica el microambiente local (difusión del antibiótico, proximidad celular y adhesión a superficies).

| Variable | Nombre | Significado | Unidades (datos crudos) |
|---|---|---|---|
| $x(t)$ | Bacterias resistentes | Densidad de bacterias que sobreviven al antibiótico | $10^{7}$ UFC/mL |
| $y(t)$ | Bacterias sensibles | Densidad de bacterias susceptibles al antibiótico | $10^{7}$ UFC/mL |
| $z(t)$ | Biomasa de biopelícula | Cantidad de matriz de biopelícula formada | µg/cm² |
| $t$ | Tiempo | Variable independiente, $t\in[0,26]$ | h |

En el modelo, las variables están **suavizadas y normalizadas** (cada una dividida entre su valor máximo), por lo que son adimensionales y toman valores entre $0$ y $1$.

[Volver al contenido](#contenido)

---

<a id="datos"></a>
## Datos experimentales y preprocesamiento

Los datos constan de **14 mediciones** de cada variable, cada **2 h**, en el intervalo $t\in[0,26]$ h. La función `getdata` permite aplicar dos transformaciones:

- **Suavizado:** filtro gaussiano con ventana de 5 puntos, `smoothdata(·,'gaussian',5)`.
- **Normalización:** división de cada variable entre su valor máximo.

| Datos crudos | Datos suavizados |
|:---:|:---:|
| <img src="Simulaciones%20numericas/data_raw.png" width="420"> | <img src="Simulaciones%20numericas/data_smooth.png" width="420"> |
| **Datos normalizados** | **Datos normalizados y suavizados** |
| <img src="Simulaciones%20numericas/data_norm.png" width="420"> | <img src="Simulaciones%20numericas/data_norm_smooth.png" width="420"> |

El modelo se identifica y ajusta con los **datos normalizados y suavizados**. Las condiciones iniciales correspondientes son:

$$
x(0)=0.1134,\qquad y(0)=1.0000,\qquad z(0)=0.0958.
$$

Al inicio, la población sensible está en su máximo, mientras que las resistentes y la biopelícula representan alrededor del $10\%$ de sus valores máximos.

[Volver al contenido](#contenido)

---

<a id="modelo"></a>
## Modelo matemático

El sistema de EDOs autónomas identificado mediante regresión simbólica es:

$$
\frac{dx}{dt}=p_1xy+p_2xz-p_3x,
$$

$$
\frac{dy}{dt}=-p_4xyz+p_5xy-p_6y,
$$

$$
\frac{dz}{dt}=p_7z-p_8yz-p_9xz^2,
$$

donde todos los parámetros son positivos y las condiciones iniciales son no negativas.

La búsqueda en Eureqa se planteó con la forma $D(v,t,1)=f(x,y,z)\,v$ para $v=x,y,z$, de modo que cada término de una ecuación contiene a su propia variable. Se usaron como bloques constantes, variables, suma, resta y multiplicación. La ecuación de $z$ se adaptó de una solución de Eureqa ($z$, $yz^3$, $xz^2$), sustituyendo el término $yz^3$ por $yz$, para que todos los equilibrios del sistema tengan forma cerrada.

| Término | Ecuación | Tipo | Interpretación propuesta |
|---|:---:|:---:|---|
| $p_1xy$ | $\dot{x}$ | Bilineal, positivo | Ganancia de resistentes por encuentros con sensibles (conjugación) |
| $p_2xz$ | $\dot{x}$ | Bilineal, positivo | Favorecimiento de las resistentes asociado a la biopelícula |
| $-p_3x$ | $\dot{x}$ | Lineal, negativo | Pérdida neta de resistentes (mortalidad y costo de la resistencia) |
| $-p_4xyz$ | $\dot{y}$ | Trilineal, negativo | Pérdida acelerada de sensibles cuando coinciden $x$, $y$ y $z$ |
| $p_5xy$ | $\dot{y}$ | Bilineal, positivo | Efecto fenomenológico de las resistentes sobre las sensibles |
| $-p_6y$ | $\dot{y}$ | Lineal, negativo | Eliminación neta de sensibles bajo el tratamiento |
| $p_7z$ | $\dot{z}$ | Lineal, positivo | Crecimiento intrínseco de la biopelícula |
| $-p_8yz$ | $\dot{z}$ | Bilineal, negativo | Reducción de biopelícula asociada a las sensibles |
| $-p_9xz^2$ | $\dot{z}$ | No lineal, negativo | Saturación de la biopelícula dependiente de las resistentes |

[Volver al contenido](#contenido)

---

<a id="ajuste"></a>
## Estimación de parámetros

Los parámetros se estiman con la función `fitmodel`, que integra el sistema con el método de Heun ($\Delta t=10^{-2}$), interpola la solución en los tiempos de medición y minimiza la suma de cuadrados de los residuos con `fitnlm`. Como valores iniciales se usan los coeficientes de la regresión simbólica.

| Parámetro | Estimación | Error estándar | IC 95% | Valor $p$ |
|:---:|:---:|:---:|:---:|:---:|
| $p_1$ | $0.63827$ | $0.07476$ | $[0.48617,\ 0.79036]$ | $7.25\times10^{-10}$ |
| $p_2$ | $0.56751$ | $0.08599$ | $[0.39255,\ 0.74246]$ | $1.67\times10^{-7}$ |
| $p_3$ | $0.55487$ | $0.08681$ | $[0.37825,\ 0.73149]$ | $3.06\times10^{-7}$ |
| $p_4$ | $0.96940$ | $0.10986$ | $[0.74588,\ 1.19290]$ | $3.37\times10^{-10}$ |
| $p_5$ | $0.36429$ | $0.09078$ | $[0.17959,\ 0.54898]$ | $3.24\times10^{-4}$ |
| $p_6$ | $0.06043$ | $0.01313$ | $[0.03372,\ 0.08714]$ | $5.92\times10^{-5}$ |
| $p_7$ | $0.42504$ | $0.05517$ | $[0.31280,\ 0.53729]$ | $7.15\times10^{-9}$ |
| $p_8$ | $0.26138$ | $0.06019$ | $[0.13892,\ 0.38384]$ | $1.26\times10^{-4}$ |
| $p_9$ | $0.44298$ | $0.05869$ | $[0.32357,\ 0.56239]$ | $1.11\times10^{-8}$ |

Con variables normalizadas, todos los parámetros tienen unidades de $\mathrm{h}^{-1}$.

| Criterio | Valor |
|---|:---:|
| Cantidad de datos $n$ | $42$ |
| Cantidad de parámetros $k$ | $9$ |
| Grados de libertad | $33$ |
| $R^2$ ajustada | $0.999$ |
| Suma residual de cuadrados (RSS) | $0.007$ |
| AIC corregido (AICc) | $-223.893$ |

Todos los parámetros son significativos ($p<0.001$) y ningún intervalo de confianza contiene al cero.

[Volver al contenido](#contenido)

---

<a id="analisis"></a>
## Análisis matemático

### 1. Positividad e invariancia

Cada ecuación del sistema tiene a su propia variable como factor común:

$$
\dot{x}=x\left(p_1y+p_2z-p_3\right),\qquad
\dot{y}=y\left(-p_4xz+p_5x-p_6\right),\qquad
\dot{z}=z\left(p_7-p_8y-p_9xz\right).
$$

Por lo tanto, sobre las fronteras del octante no negativo,

$$
\left.\dot{x}\right|_{x=0}=0,
\qquad
\left.\dot{y}\right|_{y=0}=0,
\qquad
\left.\dot{z}\right|_{z=0}=0,
$$

y el octante

```math
\mathbb{R}_{+,0}^{3}=\left\{(x,y,z)\in\mathbb{R}^{3}\ \middle|\ x\geq0,\ y\geq0,\ z\geq0\right\}
```

es positivamente invariante: toda solución con condiciones iniciales no negativas permanece en él para $t\geq0$. En particular, una población que inicia en cero permanece en cero.

### 2. Equilibrios

En un equilibrio, cada ecuación exige que su variable sea cero o que se anule su factor:

$$
A=p_1y+p_2z-p_3,\qquad
B=-p_4xz+p_5x-p_6,\qquad
C=p_7-p_8y-p_9xz.
$$

Al revisar los casos se obtienen los siguientes equilibrios:

| Equilibrio | Caso | Expresión |
|---|---|---|
| $E_1$ | $x=y=z=0$ | $(0,\ 0,\ 0)$ |
| $E_2$ | $A=0,\ B=0,\ z=0$ | $\left(\dfrac{p_6}{p_5},\ \dfrac{p_3}{p_1},\ 0\right)$ |
| $E_3$ | $A=0,\ y=0,\ C=0$ | $\left(\dfrac{p_2p_7}{p_3p_9},\ 0,\ \dfrac{p_3}{p_2}\right)$ |
| $E_4,\ E_5$ | $A=B=C=0$ | Interiores (ecuación cuadrática) |

Los demás casos no tienen solución: con $x=0$, el factor $B=-p_6\neq0$ obliga a $y=0$, y $C=p_7\neq0$ obliga a $z=0$; con $y=0$ y $z=0$, el factor $A=-p_3\neq0$.

Para los equilibrios interiores, de $A=0$ y $B=0$ se despejan

$$
y^\ast=\frac{p_3-p_2z^\ast}{p_1},\qquad
x^\ast=\frac{p_6}{p_5-p_4z^\ast},
$$

y al sustituir en $C=0$ se obtiene una ecuación cuadrática en $z^\ast$:

$$
-p_2p_4p_8\,z^2+\left[p_8\left(p_3p_4+p_2p_5\right)-p_1p_4p_7-p_1p_6p_9\right]z+p_1p_5p_7-p_3p_5p_8=0.
$$

Sus dos raíces dan $E_4$ y $E_5$. En la salida simbólica de MATLAB, la raíz cuadrada del discriminante aparece abreviada como $\sigma_1$. Los equilibrios interiores tienen sentido biológico solo si el discriminante es no negativo y sus tres componentes son positivas.

### 3. Matriz Jacobiana

$$
J=
\begin{bmatrix}
p_1y+p_2z-p_3 & p_1x & p_2x\\
y\left(p_5-p_4z\right) & p_5x-p_6-p_4xz & -p_4xy\\
-p_9z^2 & -p_8z & p_7-p_8y-2p_9xz
\end{bmatrix}.
$$

### 4. Estabilidad asintótica local

#### Equilibrio $E_1$

La matriz es diagonal, con valores propios

$$
\lambda_1=-p_3,\qquad \lambda_2=-p_6,\qquad \lambda_3=p_7>0.
$$

Como $p_7>0$, **$E_1$ es inestable para cualquier valor de los parámetros**: una biopelícula incipiente crece cerca del origen.

#### Equilibrio $E_2$

El valor propio asociado a $z$ es

$$
\lambda_z=p_7-\frac{p_3p_8}{p_1},
$$

por lo que $E_2$ es inestable si $p_7>p_3p_8/p_1$, que se cumple con los parámetros estimados ($\lambda_z\approx0.198$).

#### Equilibrio $E_3$

En $E_3$ se cumplen $p_2z^\ast=p_3$ y $p_9x^\ast z^\ast=p_7$, y la Jacobiana se separa en bloques:

$$
J(E_3)=
\begin{bmatrix}
0 & p_1x^\ast & p_2x^\ast\\
0 & x^\ast\left(p_5-p_4z^\ast\right)-p_6 & 0\\
-p_9z^{\ast2} & -p_8z^\ast & -p_7
\end{bmatrix}.
$$

- El valor propio asociado a $y$ es $\lambda_y=x^\ast\left(p_5-p_4z^\ast\right)-p_6$.
- El bloque de $x$ y $z$ tiene traza $-p_7<0$ y determinante $p_2p_9x^\ast z^{\ast2}>0$, por lo que sus dos valores propios tienen parte real negativa para cualquier valor de los parámetros.

Por lo tanto, **$E_3$ es localmente asintóticamente estable si y solo si**

$$
\frac{p_2p_7}{p_3p_9}\left(p_5-\frac{p_3p_4}{p_2}\right)<p_6.
$$

Con los parámetros estimados, el lado izquierdo vale $\approx-0.573<p_6=0.060$, de modo que la condición se cumple: **la población sensible se extingue y las resistentes coexisten con la biopelícula**.

[Volver al contenido](#contenido)

---

<a id="equilibrios"></a>
## Cálculo simbólico y numérico de equilibrios

El cuaderno calcula los equilibrios con `solve` y la matriz Jacobiana con `jacobian` (Symbolic Math Toolbox):

```matlab
syms x y z p1 p2 p3 p4 p5 p6 p7 p8 p9
dx = p1*x*y + p2*x*z - p3*x == 0;
dy = - p4*x*y*z + p5*x*y - p6*y == 0;
dz = p7*z - p8*y*z - p9*x*z^2 == 0;
Eqs = solve([dx,dy,dz], [x,y,z]);
```

Las expresiones resultantes se programan en la función `equilibria`, que evalúa los equilibrios con los parámetros estimados, calcula los valores propios de la Jacobiana en cada uno y los clasifica:

| Equilibrio $(x^\ast,y^\ast,z^\ast)$ | Valores propios | Clasificación |
|---|---|---|
| $E_1=(0,\ 0,\ 0)$ | $-0.555,\ -0.060,\ 0.425$ | Inestable (silla) |
| $E_2=(0.1659,\ 0.8693,\ 0)$ | $-0.183,\ 0.183,\ 0.198$ | Inestable (silla) |
| $E_3=(0.9814,\ 0,\ 0.9777)$ | $-0.21\pm0.44i,\ -0.63$ | **Estable (foco estable)** |
| $E_4=(0.0475,\ 1.7016,\ -0.9360)$ | — | Sin sentido biológico ($z^\ast<0$) |
| $E_5=(1.8314,\ 0.5655,\ 0.3417)$ | $-0.32\pm0.27i,\ 0.37$ | Inestable |

El equilibrio estable $E_3$ coincide con el estado final de los datos normalizados, $(x,y,z)\approx(1.00,\ 0.01,\ 0.96)$. Los valores propios complejos indican que las trayectorias se aproximan a él con oscilaciones amortiguadas.

[Volver al contenido](#contenido)

---

<a id="simulaciones"></a>
## Experimentación *in silico*

### 1. Ajuste del modelo a los datos

Solución del modelo con los parámetros estimados (Runge–Kutta de cuarto orden, $\Delta t=10^{-2}$) frente a los datos normalizados y suavizados:

<p align="center">
<img src="Simulaciones%20numericas/data_normalize_smooth_fit.png" width="380">
</p>

El modelo reproduce el crecimiento sigmoidal de las resistentes, la caída abrupta de las sensibles entre $t\approx10$ h y $t\approx16$ h, y la acumulación y estabilización de la biopelícula.

### 2. Convergencia al equilibrio estable

Simulación a largo plazo ($t\in[0,1000]$) desde la condición inicial de los datos. La cruz roja indica los equilibrios del sistema y el círculo la condición inicial:

<p align="center">
<img src="Simulaciones%20numericas/Stability_Modelo.png" width="700">
</p>

Las trayectorias convergen, con oscilaciones amortiguadas, al equilibrio estable $E_3$: las bacterias sensibles desaparecen y el sistema queda dominado por bacterias resistentes y biopelícula madura.

[Volver al contenido](#contenido)

---

<a id="interpretacion"></a>
## Interpretación biológica y limitaciones

El modelo describe el **fracaso del tratamiento antibiótico** por selección de bacterias resistentes en presencia de biopelícula. El equilibrio estable $E_3$ representa la extinción de la población sensible y la coexistencia de resistentes y biopelícula, mientras que la condición de estabilidad muestra que este estado persiste mientras la pérdida de sensibles ($p_6$ y $p_4$) domine sobre su ganancia ($p_5$).

Sin embargo, la mayoría de los términos tienen carácter **fenomenológico o hipotético**:

- La regresión simbólica no es única: distintas combinaciones de términos pueden ajustar los mismos 14 puntos sin corresponder al mecanismo real.
- El término $+p_5xy$ en la ecuación de las sensibles y el crecimiento $p_7z$ sin dependencia explícita de células productoras son difíciles de justificar mecanísticamente.
- El modelo no incluye explícitamente la concentración del antibiótico, los nutrientes ni la estructura espacial de la biopelícula, por lo que sus parámetros son efectivos.

Un buen ajuste no valida por sí solo un mecanismo biológico; se recomiendan experimentos con mayor resolución temporal, réplicas, mediciones de la concentración de antibiótico y análisis de identificabilidad de parámetros.

[Volver al contenido](#contenido)

---

<a id="flujo"></a>
## Flujo de trabajo computacional

```mermaid
flowchart LR
    A[Datos experimentales] --> B[getdata: suavizado y normalización]
    B --> C[Regresión simbólica: Eureqa]
    C --> D[Modelo de tres EDOs]
    D --> E[fitmodel: estimación de parámetros]
    E --> F[Bioestadísticos y bondad de ajuste]
    E --> G[plotfitting: modelo vs datos]
    D --> H[Análisis matemático]
    H --> H1[Positividad]
    H --> H2[Equilibrios simbólicos]
    H2 --> H3[Jacobiana y estabilidad local]
    E --> I[equilibria: equilibrios numéricos y valores propios]
    H3 --> J[Condición de estabilidad de E3]
    I --> K[odesolver + plotCCI: convergencia al equilibrio]
    J --> K
    K --> L[Figuras PDF vectoriales]
```

El flujo conecta los datos experimentales con el modelo identificado y su análisis cualitativo: la condición de estabilidad obtenida analíticamente se verifica mediante simulación.

[Volver al contenido](#contenido)

---

<a id="actividades"></a>
## Secciones del cuaderno MATLAB

El archivo `Proyecto_MartinezM25210052.mlx` constituye el cuaderno computacional principal y se organiza en las siguientes secciones:

### 1. Información general

- Nombre del alumno, número de control, correo institucional, asignatura y docente.
- Limpieza del espacio de trabajo.

### 2. Datos crudos, suavizados, normalizados y normalizados-suavizados

- Lectura de los datos con `getdata` en sus cuatro variantes.
- Exportación de cada conjunto a `.csv` y de su figura a `.pdf` con `plotsys`.

### 3. Datos ajustados del sistema

- Estimación de parámetros con `fitmodel` y reporte de bioestadísticos.
- Almacenamiento de los parámetros en `par_modelo.mat`.
- Simulación con los parámetros estimados y comparación con los datos (`plotfitting`).

### 4. Equilibrios y estabilidad

- Equilibrios simbólicos con `solve`.
- Equilibrios numéricos con los parámetros estimados.
- Matriz Jacobiana con `jacobian`.
- Estabilidad local con `equilibria` y simulación a largo plazo con `plotCCI`.

### 5. Funciones

- Datos y gráficas (`getdata`, `plotsys`, `plotfitting`, `plotCCI`).
- Estimación de parámetros (`fitmodel`).
- Métodos numéricos (`odesolver`).
- Equilibrios y estabilidad (`equilibria`).

[Volver al contenido](#contenido)

---

<a id="funciones"></a>
## Funciones auxiliares

| Función | Propósito |
|---|---|
| `getdata` | Lee los datos y aplica opcionalmente suavizado gaussiano y normalización entre el máximo |
| `plotsys` | Grafica las tres series temporales y exporta la figura en PDF |
| `fitmodel` | Integra el modelo con Heun, estima los parámetros con `fitnlm` y reporta bioestadísticos ($R^2_a$, RSS, AICc, IC 95%, valores $p$) |
| `plotfitting` | Compara la solución del modelo con los datos |
| `odesolver` | Integra el sistema con Euler, Heun o Runge–Kutta de cuarto orden y submuestrea la solución |
| `equilibria` | Evalúa los equilibrios del sistema, calcula los valores propios de la Jacobiana y clasifica su estabilidad |
| `plotCCI` | Grafica $x(t)$, $y(t)$, $z(t)$ y la trayectoria en el espacio de fase, marcando la condición inicial y los equilibrios |

Todas las figuras se exportan con `exportgraphics(...,'ContentType','vector')`.

[Volver al contenido](#contenido)

---

<a id="estructura"></a>
## Estructura del repositorio

```text
.
├── README.md
├── Proyecto_MartinezM25210052.mlx       # Cuaderno computacional principal
├── Proyecto_MartinezM25210052 - Análisis e interpretación de un modelo matemático de resistencia a antibióticos.pdf
├── par_modelo.mat                       # Parámetros estimados
├── CITATION.cff                         # Metadatos para citar el repositorio
├── LICENSE                              # Licencia BSD 2-Clause
├── Datos/                               # Datos experimentales y conjuntos preprocesados (.csv)
│   ├── dataproyecto.csv
│   ├── data_raw.csv
│   ├── data_smooth.csv
│   ├── data_norm.csv
│   └── data_norm_smooth.csv
└── Simulaciones numericas/              # Figuras generadas por MATLAB (PDF vectorial y PNG para este README)
    ├── data_raw.pdf / .png
    ├── data_smooth.pdf / .png
    ├── data_norm.pdf / .png
    ├── data_norm_smooth.pdf / .png
    ├── data_normalize_smooth_fit.pdf / .png   # Ajuste del modelo a los datos
    └── Stability_Modelo.pdf / .png            # Convergencia al equilibrio estable
```

[Volver al contenido](#contenido)

---

<a id="requisitos"></a>
## Requisitos

Para ejecutar todas las secciones del repositorio se requiere:

- MATLAB (con soporte para cuadernos `.mlx`).
- Statistics and Machine Learning Toolbox.
  - `fitnlm`
  - `coefCI`
- Symbolic Math Toolbox.
  - `syms`
  - `solve`
  - `jacobian`
  - `simplify`

La regresión simbólica se realizó con **Eureqa**, de forma externa al cuaderno.

[Volver al contenido](#contenido)

---

<a id="reproducibilidad"></a>
## Reproducibilidad

Para reproducir el análisis completo:

1. Abrir `Proyecto_MartinezM25210052.mlx` en MATLAB o en MATLAB Online (botón al inicio de este documento).
2. Verificar que la ruta del archivo de datos en el cuaderno apunte a la carpeta `Datos/`.
3. Ejecutar las secciones de **datos crudos**, **suavizados**, **normalizados** y **normalizados y suavizados**.
4. Ejecutar **Datos ajustados del sistema** para estimar los parámetros y obtener los bioestadísticos.
5. Ejecutar **Equilibrios simbólicos**, **Equilibrios numéricos** y **Matriz Jacobiana**.
6. Ejecutar **Estabilidad local** para obtener la tabla de equilibrios y la simulación a largo plazo.
7. Relacionar los resultados numéricos con el análisis del documento PDF del proyecto.

### Resultados mínimos esperados

- Figuras de los datos crudos, suavizados, normalizados y normalizados-suavizados.
- Tabla de bioestadísticos con $R^2_a\approx0.999$ y todos los parámetros significativos.
- Comparación entre el modelo ajustado y los datos.
- Equilibrios simbólicos y matriz Jacobiana.
- Tabla de equilibrios con sus valores propios y clasificación de estabilidad, con $E_3$ como único equilibrio estable.
- Simulación que muestre la convergencia a $E_3$.
- Figuras vectoriales en formato PDF.

[Volver al contenido](#contenido)

---

<a id="referencias"></a>
## Referencias

[1] P. A. Valle, *Syllabus para Biología de Sistemas y Gemelos Digitales*, Tecnológico Nacional de México / Instituto Tecnológico de Tijuana, Tijuana, B.C., México, 2026. Disponible en: https://biomath.xyz/course/

[2] M. Schmidt y H. Lipson, "Distilling free-form natural laws from experimental data", *Science*, vol. 324, no. 5923, pp. 81–85, 2009.

[3] J. W. Costerton, P. S. Stewart y E. P. Greenberg, "Bacterial biofilms: A common cause of persistent infections", *Science*, vol. 284, no. 5418, pp. 1318–1322, 1999.

[4] B. R. Levin, F. M. Stewart y L. Chao, "Resource-limited growth, competition, and predation: A model and experimental studies with bacteria and bacteriophage", *The American Naturalist*, vol. 111, no. 977, pp. 3–24, 1977.

[5] J. P. Romero y E. Ibargüen, "Sobre la resistencia bacteriana hacia antibióticos de acción bactericida y bacteriostática", *Revista Integración, Temas de Matemáticas*, vol. 32, no. 1, pp. 101–116, 2014.

[6] J. D. Murray, *Mathematical Biology I: An Introduction*, 3.ª ed. Springer, 2002.

[7] P. De Leenheer y D. Aeyels, "Stability properties of equilibria of classes of cooperative systems", *IEEE Transactions on Automatic Control*, vol. 46, no. 12, pp. 1996–2001, 2001.

[Volver al contenido](#contenido)

---

<a id="licencia"></a>
## Licencia y cita

Este repositorio se distribuye bajo la licencia **BSD 2-Clause** (ver `LICENSE`). Para citarlo, utilice los metadatos de `CITATION.cff` o el botón *Cite this repository* de GitHub.

[Volver al contenido](#contenido)

---

<a id="uso"></a>
## Uso académico

Este repositorio se utiliza con fines docentes en la asignatura **Modelado Matemático** de la **Maestría en Ciencias de la Ingeniería**. El cuaderno computacional debe complementarse con la interpretación matemática y biológica de los resultados; la ejecución del código por sí sola no sustituye el análisis del sistema dinámico.
