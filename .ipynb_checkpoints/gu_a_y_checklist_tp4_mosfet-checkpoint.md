# Guía Rápida y Checklist — TP4: Escalamiento MOSFET y Canal Corto

> **Recordatorio clave para la nota:** El docente enfatizó que lo más importante no es solo sacar los números o gráficos, sino el **análisis físico** detrás de cada resultado (justificar *por qué* falla el transistor planar, qué límite se activa primero y *cómo* lo resuelve el FinFET).

---

## 1. Qué va a pedir el docente hoy (Estructura probable del TP)

### Parte A: Caracterización del Caso Base (Canal Largo, $\kappa = 1$)
* **Parámetros de referencia:** $L = 1\ \mu\text{m}$, $W = 3\ \mu\text{m}$, $t_{ox} = 25\text{ nm}$, $x_j = 100\text{ nm}$, $N_A = 2 \times 10^{16}\text{ cm}^{-3}$, $\mu_n = 400\text{ cm}^2/(\text{V}\cdot\text{s})$, $V_{DD} = 1\text{ V}$.
* **Cálculos analíticos:** $C'_{ox}$, $\psi_B$, $\gamma$, $m$, $V_T$, pendiente subumbral $S$ y corriente de fuga $I_{off}$ (en $V_{GS} = 0\text{ V}$, $V_{DS} = 1\text{ V}$).
* **Resultados esperados ($\kappa = 1$):**
  * $C'_{ox} \approx 0.138\ \mu\text{F/cm}^2$ | $\psi_B \approx -375.8\text{ mV}$ | $\gamma \approx 0.59\text{ V}^{1/2}$ | $m = 1.34$
  * $V_T(\text{cl}) \approx 337\text{ mV}$ | $V_{PT} \approx 7.90\text{ V}$
  * $S \approx 79.9\text{ mV/dec}$ (**Cumple** $< 90\text{ mV/dec}$)
  * $I_{off} \approx 0.002\text{ nA}$ (**Cumple** $< 10\text{ nA}$)

### Parte B: Escalamiento a Campo Constante ($\kappa$) y Efectos de Canal Corto
* **Evaluación de límites:** Determinar qué fenómeno rompe primero al transistor al reducir $L$ como $1/\kappa$:
  1. **Punch-Through ($V_{PT}$):** Es el límite crítico.
     * $V_{PT} = V_{DD}/\kappa$ en **$\kappa \approx 3.53$** ($L \approx 283\text{ nm}$): entra en la zona de trabajo.
     * $V_{PT} = 0\text{ V}$ en **$\kappa \approx 4.02$** ($L \approx 249\text{ nm}$): las zonas de vaciamiento (SCR) de *source* y *drain* se tocan sin tensión aplicada.
  2. **Colapso de $V_T$ (carga compartida):** Recién llega a $0\text{ V}$ en **$\kappa \approx 11.72$** ($L \approx 85\text{ nm}$), mucho después de que el dispositivo ya falló por *punch-through*.
* **Caracterización en SPICE:**
  * Curvas de transferencia $I_D$ vs. $V_{GS}$ en escala semilog para $V_{DS} = 0.05\text{ V}$ y $V_{DS} = 1\text{ V}$.
  * Extracción de $I_{off}$, $S$ y **DIBL** (con criterio de corriente constante, ej. $10 \times I_{off}$).
  * Curvas de salida $I_D$ vs. $V_{DS}$ para observar pérdida de saturación horizontal (modulación de canal, velocidad de saturación y DIBL).

### Parte C: Criterios de Diseño Aceptables
| Métrica | Criterio aceptable | Límite físico / Referencia |
| :--- | :--- | :--- |
| **Pendiente subumbral ($S$)** | $< 90\text{ mV/dec}$ | Límite ideal a $300\text{ K}$: $60\text{ mV/dec}$ |
| **Corriente de fuga ($I_{off}$)** | $< 10\text{ nA}$ | Medida en $V_{GS} = 0\text{ V}$, $V_{DS} = V_{DD}$ |
| **DIBL** | $< 100\text{ mV/V}$ | $\text{DIBL} = \frac{V_T(V_{DS,\text{bajo}}) - V_T(V_{DS,\text{alto}})}{V_{DS,\text{alto}} - V_{DS,\text{bajo}}}$ |

### Parte D: Análisis Físico y Transición al FinFET
* **Por qué falla el escalamiento planar:** $L$ baja como $1/\kappa$, pero los anchos de vaciamiento ($x_d$) bajan más lento ($\sim 1/\sqrt{\kappa}$). Las SCR invaden el canal, el *drain* le roba control electrostático al *gate* (DIBL), $m$ crece y se disparan $S$ e $I_{off}$.
* **Por qué no alcanza con subir $N_A$:** Aumentar el dopaje achica las SCR y frena el *punch-through*, pero aumenta $V_T$, degrada la movilidad $\mu$, aumenta la capacitancia de vaciamiento (empeora $S$) y genera campos eléctricos extremos en el *drain* (avalancha, electrones calientes y túnel).
* **Por qué el FinFET resuelve el problema:** Al levantar el canal en una aleta 3D rodeada por el *gate* en **3 caras**, se recupera el control electrostático sin necesidad de dopar el sustrato. El *body* pasa a ser **intrínseco** (se elimina el compromiso de $N_A$), manteniendo $S$ cerca de $60\text{ mV/dec}$, $I_{off}$ muy baja y DIBL controlado.

---

## 2. Machete de Parámetros SPICE (BSIM3v3 — Level 49)

| Parámetro | Qué modela físicamente | Efecto en las curvas |
| :--- | :--- | :--- |
| **`U0`** | Movilidad base ($\mu_0$) | Escala la corriente $I_D$ en triodo y saturación. |
| **`UA` / `UB`** | Degradación de movilidad por campo vertical | Reduce $I_D$ a $V_{GS}$ altos. |
| **`VSAT`** | Velocidad de saturación ($v_{sat}$) | Satura antes y hace que $I_{D,\text{sat}}$ crezca lineal con $(V_{GS}-V_T)$ en vez de cuadrática. |
| **`ETA0`** | Coeficiente de DIBL en subumbral | Corre $I_D(V_{GS})$ a la izquierda al subir $V_{DS}$ (baja $V_T$ y sube $I_{off}$). |
| **`NFACTOR`** | Factor de idealidad subumbral ($m$) | Aumenta la pendiente subumbral $S$. |
| **`PCLM` / `VACLM`** | Modulación de largo del canal ($\lambda$) | Aumenta la pendiente de $I_D$ vs. $V_{DS}$ en saturación. |
| **`TOX`** | Espesor del óxido ($t_{ox}$) | Afecta $C'_{ox}$, $V_T$, $m$ y campo vertical. |

---

## 3. Checklist de lo que hay que tener preparado

### Entorno y Archivos
- [ ] Carpeta dedicada (ej. `TP4_MOSFET`) con el notebook y los esquemáticos en el **mismo directorio**.
- [ ] **JupyterLab** (o VS Code con extensión Jupyter) verificado y abriendo sin errores.
- [ ] Archivo `tp4_mosfet.ipynb` guardado y probado con **Kernel → Restart Kernel and Run All Cells**:
  - [ ] **Celda 1:** Imports (`numpy`, `matplotlib.pyplot`, `scipy.optimize.brentq`, `re`) y constantes físicas.
  - [ ] **Celda 2:** Parámetros del caso base y función `evaluar_mosfet(kappa)`.
  - [ ] **Celda 3:** Impresión del caso base, raíces de $\kappa$ y gráficos de $V_{PT}(\kappa)$ y $V_T(\kappa)$.
  - [ ] **Celda 4:** Extractor de LTspice (`cargar_ltspice_steps` con soporte de sufijos `m`, `u`, `n`, `p` + `analizar_curvas_transferencia` + `graficar_curvas_salida`).
  - [ ] **Celda 5 (Markdown):** Plantilla con los criterios de diseño lista para redactar conclusiones.

### LTspice
- [ ] Esquemático base (`mosfet_base.asc`) armado con:
  - [ ] Transistor `nmos4` con **Source** y **Body** conectados a **GND**.
  - [ ] Fuente `Vgs` en el Gate y fuente `Vds` con valor `{Vds}` en el Drain.
  - [ ] Directivas listas:
    - `.dc Vgs 0 1 0.005` y `.step param Vds list 0.05 1` (para transferencia).
    - `;.dc Vds 0 1 0.01 Vgs 0 1 0.2` (comentada, lista para curvas de salida).
- [ ] Recordar el flujo de exportación: clic en el gráfico (`Id(M1)`) → **File → Export data as text** → guardar en la carpeta del notebook.

### Atajos útiles de Jupyter (para trabajar rápido sin IA)
* `Shift + Enter`: ejecutar celda y pasar a la siguiente.
* `Ctrl + Enter`: ejecutar celda y quedarse en la misma.
* `Esc` luego `M`: cambiar celda a Markdown (texto).
* `Esc` luego `Y`: cambiar celda a Código.
* `Tab`: autocompletar nombres de funciones/variables.
* `funcion?` (ej. `np.polyfit?`): ver ayuda y parámetros de una función.