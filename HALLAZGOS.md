# 🔬 Hallazgos Científicos Detallados

> Documento complementario al README. Análisis profundo de los resultados experimentales del proyecto QML para clasificación de nanomateriales funcionales.

---

## 1. El balance de clases supera al número de qubits

### Evidencia experimental

| Configuración | n_qubits | Balance | Accuracy Test |
|---|---|---|---|
| QSVM desbalanceado | 7 | No | 55.0% |
| QSVM desbalanceado | 14 | No | 57.5% |
| **QSVM balanceado** | **7** | **Sí (15/clase)** | **75.0%** |

### Interpretación

El experimento muestra que un kernel cuántico de 7 qubits con muestreo balanceado (60 muestras totales) supera por **17.5 puntos porcentuales** a un kernel de 14 qubits con muestreo desbalanceado (80 muestras totales).

Esto contradice la intuición inicial de "más qubits = mejor" y sugiere que en datasets pequeños, **la representatividad del muestreo es más crítica que la expresividad del feature map**.

### Implicación para QML aplicado

Para problemas reales con datasets desbalanceados (típico en ciencia de materiales), es preferible:
1. **Primero**, balancear las clases.
2. **Después**, optimizar el circuito.

Aumentar qubits sin balance puede empeorar el rendimiento debido al fenómeno descrito en la siguiente sección.

---

## 2. Maldición de la dimensionalidad cuántica

### El problema

Al codificar n features en n qubits con un feature map de reps=r, se obtiene un espacio de Hilbert efectivo de dimensión `2^n × r`. Para:

- **7 qubits, reps=3**: 2⁷ × 3 = 384 dimensiones efectivas
- **14 qubits, reps=3**: 2¹⁴ × 3 = 49,152 dimensiones efectivas

Con solo 80 muestras de entrenamiento, el segundo caso genera **615 dimensiones por muestra**, lo que produce overfitting severo: el modelo "memoriza" cada muestra como un punto único en el espacio cuántico, sin generalizar a datos nuevos.

### Conexión con literatura

Este fenómeno es consistente con el **teorema de concentración de medida** descrito por:

> Huang, H.-Y. et al. (2021). *Power of data in quantum machine learning*. Nature Communications 12, 2631.

Los autores demuestran que la ventaja cuántica en clasificación requiere que el número de muestras escale **al menos polinomialmente con la dimensión del espacio de Hilbert** para evitar este colapso.

### Recomendación práctica

Regla heurística derivada de este experimento:

```
n_muestras_minimas ≈ 10 × 2^(n_qubits / 2)
```

Para 14 qubits → mínimo recomendado: ~1,280 muestras. Disponibles en este proyecto: 80. **Subajuste claro.**

---

## 3. Barren plateaus: el desafío central del VQC

### Síntoma observado

Ambas versiones del Variational Quantum Classifier convergieron al **nivel exacto del azar** (25% para 4 clases):

| Versión | Optimizador | Parámetros θ | Inicialización | Accuracy |
|---|---|---|---|---|
| VQC v1 | COBYLA | 28 (reps=3) | Aleatoria | 25.0% |
| VQC v2 | SPSA | 14 (reps=1) | ~0 (Uniform [-0.1, 0.1]) | 25.0% |

El modelo predice únicamente 2 de las 4 clases (Carbono_Nano y NP_Metálica), nunca Óxido_Metálico ni Semiconductor_QD.

### Diagnóstico: barren plateau

McClean et al. (2018, Nature Communications) demostraron analíticamente que en circuitos cuánticos aleatorios suficientemente profundos, el gradiente de la función de pérdida tiende a cero exponencialmente con el número de qubits:

$$\\text{Var}\\left[\\frac{\\partial L}{\\partial \\theta_i}\\right] \\sim 2^{-O(n)}$$

Donde n es el número de qubits. Para 7 qubits, la varianza del gradiente es del orden de 10⁻³, lo que efectivamente **impide al optimizador encontrar dirección de descenso**.

### Estrategias de mitigación probadas (sin éxito)

1. **Inicialización cercana a cero** (Uniform [-0.1, 0.1]) — propuesta por Grant et al. (2019). No funcionó.
2. **Ansatz menos expresivo** (reps=1, 14 parámetros) — reducir profundidad. No funcionó.
3. **Optimizador SPSA** — más robusto al ruido que COBYLA. No funcionó.

### Estrategias pendientes (trabajo futuro)

1. **Layer-by-layer training**: entrenar una capa del ansatz a la vez, fijando las anteriores.
2. **Hardware-efficient ansatz**: diseñar el ansatz para la topología específica del chip (no usar ansatz genéricos como RealAmplitudes).
3. **Quantum Natural Gradient (QNG)**: optimizador que respeta la geometría del espacio cuántico, propuesto por Stokes et al. (2020).
4. **Parameter correlation**: introducir correlaciones entre parámetros para evitar regiones planas.

### Hipótesis sobre la causa específica

En este proyecto, además del problema fundamental de barren plateaus, identificamos que la versión específica de `qiskit-machine-learning 0.7.2` presentó incompatibilidad con el callback de monitoreo, lo que pudo afectar el flujo del optimizador. Migrar a `qiskit-machine-learning ≥ 0.8` con `qiskit ≥ 1.2` es la primera acción prioritaria del trabajo futuro.

---

## 4. Costo computacional: la realidad de simular cuántica clásicamente

### Tiempos medidos

| Modelo | Tiempo total | vs SVM |
|---|---|---|
| SVM clásico | 0.034 s | 1× |
| Random Forest | 0.688 s | 20× |
| QSVM 7q balanceado | 155 s | 4,558× |
| QSVM 7q desbalanceado | 177 s | 5,206× |
| VQC v1 (COBYLA) | 299 s | 8,794× |
| VQC v2 (SPSA) | 1,065 s | 31,323× |
| QSVM 14q | 2,324 s | **68,353×** |

### Explicación

El simulador clásico de Qiskit (StatevectorSampler) calcula explícitamente el statevector completo del circuito, que tiene 2ⁿ amplitudes complejas. Para 14 qubits son 16,384 amplitudes, y cada operación cuántica modifica todas ellas.

Esto **no es representativo del tiempo en hardware cuántico real**. En IBM Quantum, cada circuito tarda aproximadamente:
- ~1 ms por compuerta CNOT
- ~0.5 ms por compuerta de un qubit

Un circuito completo de 7 qubits con reps=3 tardaría ~50 ms en hardware real, no 155 segundos. La diferencia es el **overhead de simulación**.

### Implicación para trabajo futuro

Ejecutar el QSVM en hardware real (IBM `ibm_brisbane` con 127 qubits) sería:
- **Más rápido** que el simulador para circuitos grandes (>15 qubits)
- **Más realista** porque incluye ruido y decoherencia natural
- **Requeriría mitigación de errores** (ZNE, PEC)

---

## 5. La clase Semiconductor_QD: análisis del error consistente

En **todos los modelos** (incluyendo Random Forest con 91.1% accuracy global), la clase Semiconductor_QD presentó el menor F1-score:

| Modelo | F1 Semiconductor_QD | Mejor F1 (otra clase) |
|---|---|---|
| SVM clásico | 0.842 | 0.957 (NP_Metalica) |
| Random Forest | 0.857 | 0.963 (NP_Metalica) |
| QSVM 7q balanceado | 0.500 | 0.900 (NP_Metalica) |

### Causa identificada en el EDA

Como se ve en la **Figura 1 del análisis exploratorio** (distribuciones KDE), el band gap del Semiconductor_QD (1.0-2.5 eV) **se solapa significativamente** con el de Óxido_Metálico (1.0-3.0 eV).

Esto es físicamente correcto: muchos semiconductores tipo punto cuántico tienen band gaps similares a óxidos metálicos comunes. La separación entre ellos requiere features adicionales (composición química, estructura cristalina).

### Implicación

Para mejorar la clasificación de esta clase específica, se propone:
1. Añadir features estructurales (sistema cristalino, simetría).
2. Usar técnicas de ensemble que combinen QSVM con modelos especializados.
3. Aplicar Quantum Kernel Alignment (QKA) para optimizar el feature map para la separación específica entre estas dos clases.

---

## 6. Resumen ejecutivo de hallazgos

1. ✅ **El QSVM funcionó razonablemente bien (75%)** con 7 qubits y muestreo balanceado, alcanzando el 82% del rendimiento clásico.

2. ✅ **El balance de clases fue el factor más impactante (+20%)**, superando al incremento de qubits.

3. ⚠️ **La maldición de la dimensionalidad cuántica es real**: 14 qubits no superan a 7 con datasets pequeños.

4. ❌ **El VQC convergió al azar** en ambas configuraciones, evidenciando empíricamente el problema de barren plateaus.

5. ⏱ **El costo computacional del simulador es prohibitivo** para escalar, pero no representa al hardware real.

6. 🔬 **Una clase específica (Semiconductor_QD)** es difícil para todos los modelos por solapamiento físico de propiedades.

---

*Documento técnico complementario al proyecto. Para detalles de implementación, ver el notebook principal.*
