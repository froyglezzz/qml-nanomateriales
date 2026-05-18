# 🔬 Quantum Machine Learning para Clasificación de Nanomateriales Funcionales

[![Python](https://img.shields.io/badge/Python-3.11-blue.svg)](https://www.python.org/)
[![Qiskit](https://img.shields.io/badge/Qiskit-1.0-6929C4.svg)](https://qiskit.org/)
[![IBM Quantum](https://img.shields.io/badge/IBM_Quantum-Platform-052FAD.svg)](https://quantum.ibm.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Materials Project](https://img.shields.io/badge/Data-Materials_Project-00C896.svg)](https://materialsproject.org/)

> **Pipeline completo de Quantum Machine Learning aplicado a la clasificación de cuatro familias de nanomateriales funcionales, usando datos reales calculados con DFT desde Materials Project.**

---

## 📋 Tabla de contenidos

- [Resumen](#-resumen)
- [Resultados clave](#-resultados-clave)
- [Pipeline del proyecto](#-pipeline-del-proyecto)
- [Tecnologías utilizadas](#-tecnologías-utilizadas)
- [Instalación](#-instalación)
- [Uso](#-uso)
- [Estructura del repositorio](#-estructura-del-repositorio)
- [Hallazgos científicos](#-hallazgos-científicos)
- [Limitaciones y trabajo futuro](#-limitaciones-y-trabajo-futuro)
- [Referencias](#-referencias)
- [Autor](#-autor)

---

## 🎯 Resumen

Este proyecto implementa y compara de forma sistemática modelos clásicos y cuánticos de aprendizaje automático aplicados a la **clasificación de cuatro familias de nanomateriales funcionales** (óxidos metálicos, carbono nanoestructurado, semiconductores tipo punto cuántico y nanopartículas metálicas), usando **450 materiales reales** descargados de la base de datos Materials Project con propiedades calculadas mediante Teoría del Funcional de la Densidad (DFT).

El objetivo central es responder la pregunta:

> *¿Pueden los algoritmos cuánticos clasificar nanomateriales reales con la misma precisión que los algoritmos clásicos en la era NISQ?*

---

## 📊 Resultados clave

| Modelo | Tipo | Acc Train | Acc Test | Tiempo |
|---|---|---|---|---|
| Random Forest | Clásico | 100.0% | **91.1%** | 0.7 s |
| SVM (kernel RBF) | Clásico | 94.4% | **90.0%** | 34 ms |
| **QSVM 7q balanceado ★** | **Cuántico** | **100.0%** | **75.0%** | **2.6 min** |
| QSVM 14q desbalanceado | Cuántico | 100.0% | 57.5% | 38.7 min |
| QSVM 7q desbalanceado | Cuántico | 100.0% | 55.0% | 2.9 min |
| VQC v1 (COBYLA) | Cuántico | 32.5% | 25.0% | 5.0 min |
| VQC v2 (SPSA) | Cuántico | 31.2% | 25.0% | 17.8 min |

> ★ **Mejor modelo cuántico obtenido**

### Hallazgo principal

El **balance de clases en el muestreo de entrenamiento** mejoró el QSVM de 55% a 75% (+20 puntos), un efecto **mayor que duplicar el número de qubits del circuito**.

---

## 🔄 Pipeline del proyecto

```
┌────────────┐    ┌────────────┐    ┌────────────┐    ┌────────────┐
│ Fase 0     │ →  │ Fase 1     │ →  │ Fase 2     │ →  │ Fase 3     │
│ Entorno    │    │ Dataset    │    │ EDA        │    │ Preprocess │
│ Qiskit 1.0 │    │ 450 mats   │    │ Visual     │    │ [0, π]     │
└────────────┘    └────────────┘    └────────────┘    └────────────┘
                                                            │
┌────────────┐    ┌────────────┐    ┌────────────┐          │
│ Fase 7     │ ←  │ Fase 6     │ ←  │ Fase 5     │ ←  ──────┘
│ Análisis   │    │ VQC        │    │ QSVM       │    ┌────────────┐
│ y reporte  │    │ Variacional│    │ Kernel Q   │ ←  │ Fase 4     │
└────────────┘    └────────────┘    └────────────┘    │ Clásico    │
                                                       └────────────┘
```

| Fase | Descripción | Output |
|---|---|---|
| **F0** | Instalación y verificación del entorno | `requirements.txt` |
| **F1** | Descarga de 450 nanomateriales reales desde Materials Project | `datos/*.csv` |
| **F2** | Análisis exploratorio (EDA) y visualización | 4 gráficas PNG |
| **F3** | Preprocesamiento específico para QML (normalización [0, π]) | `*.npy` |
| **F4** | Modelos clásicos baseline (SVM + Random Forest) | `~90% accuracy` |
| **F5** | QSVM con ZZFeatureMap personalizado escalable (4/7/14 qubits) | `75% accuracy` |
| **F6** | VQC con ansatz RealAmplitudes y dos optimizadores | Análisis barren plateaus |
| **F7** | Comparativa final clásico vs cuántico | Reporte y gráficas |

---

## 🛠 Tecnologías utilizadas

### Computación cuántica
- **Qiskit 1.0.2** — Framework principal de circuitos cuánticos
- **qiskit-machine-learning 0.7.2** — Algoritmos QML (QSVM, VQC)
- **qiskit-aer 0.14.2** — Simulador local de circuitos
- **qiskit-ibm-runtime** — Acceso a IBM Quantum Platform
- **qiskit-algorithms 0.3.0** — Optimizadores cuánticos

### Ciencia de datos
- **scikit-learn 1.4.0** — Modelos clásicos y métricas
- **pandas 2.1.4** — Manipulación de datos tabulares
- **numpy 1.26.4** — Operaciones numéricas
- **matplotlib 3.8.2** + **seaborn 0.13.2** — Visualización

### Datos científicos
- **mp-api 0.41.2** — Cliente oficial de Materials Project
- **pymatgen** — Análisis de estructuras cristalinas

---

## ⚙️ Instalación

### 1. Clonar el repositorio

```bash
git clone https://github.com/TU_USUARIO/qml-nanomateriales.git
cd qml-nanomateriales
```

### 2. Crear entorno virtual

```bash
# Con conda (recomendado)
conda create -n quno python=3.11
conda activate quno

# O con venv
python -m venv quno
source quno/bin/activate          # macOS/Linux
quno\Scripts\activate.bat         # Windows
```

### 3. Instalar dependencias

```bash
pip install -r requirements.txt
```

### 4. Configurar credenciales

Necesitas dos cuentas gratuitas:

#### Materials Project
1. Regístrate en [next-gen.materialsproject.org](https://next-gen.materialsproject.org/dashboard)
2. Copia tu API key del dashboard
3. Reemplaza `"TU_API_KEY_AQUI"` en el notebook

#### IBM Quantum Platform
1. Regístrate en [quantum.ibm.com](https://quantum.ibm.com)
2. Copia tu token desde Account → API Token
3. Guárdalo de forma segura ejecutando una sola vez:

```python
from qiskit_ibm_runtime import QiskitRuntimeService
QiskitRuntimeService.save_account(
    channel="ibm_quantum_platform",
    token="TU_TOKEN_AQUI",
    overwrite=True
)
```

---

## 🚀 Uso

### Ejecución del notebook completo

```bash
jupyter notebook QML_Nanomateriales_Completo.ipynb
```

Luego ejecuta las celdas en orden, desde la Fase 0 hasta la Fase 7.

### Tiempos estimados por fase

| Fase | Tiempo estimado |
|---|---|
| F0-F4 (Clásico) | ~5 minutos |
| F5 — QSVM 7q balanceado | ~3 minutos |
| F5 — QSVM 14q (opcional) | ~40 minutos |
| F6 — VQC | ~15-20 minutos |
| F7 — Análisis | ~1 minuto |

### Ejecución por fases

Si solo quieres reproducir una parte específica, las fases son independientes después de la Fase 3. Solo asegúrate de tener los archivos `.npy` generados en esa fase.

---

## 📁 Estructura del repositorio

```
qml-nanomateriales/
│
├── QML_Nanomateriales_Completo.ipynb   ← Notebook principal con todas las fases
│
├── README.md                            ← Este archivo
├── requirements.txt                     ← Dependencias del proyecto
├── LICENSE                              ← Licencia MIT
├── .gitignore                           ← Archivos ignorados por Git
│
└── docs/                                ← Documentación adicional
    └── HALLAZGOS.md                     ← Análisis científico detallado
```

> **Nota:** Los archivos `.csv` y `.npy` generados durante la ejecución no se incluyen en el repositorio. Se generan automáticamente al ejecutar el notebook.

---

## 🔬 Hallazgos científicos

### 1. Balance de clases > más qubits

El muestreo balanceado de clases mejoró el QSVM **20 puntos porcentuales**, un efecto mayor que duplicar el número de qubits del circuito. Esto sugiere que la calidad del muestreo supera al tamaño del espacio de Hilbert en datasets pequeños.

### 2. Maldición de la dimensionalidad cuántica

Aumentar de 7 a 14 qubits con data re-uploading **no mejoró el rendimiento** (57.5% vs 55.0%). El espacio de Hilbert de 2¹⁴ = 16,384 dimensiones con solo 80 muestras de entrenamiento generó overfitting severo, consistente con el fenómeno de concentración de medida [Huang et al., 2021].

### 3. Barren plateaus en VQC

Ambas configuraciones del VQC (COBYLA reps=3 con 28 parámetros, y SPSA reps=1 con 14 parámetros e inicialización ~0) convergieron al **nivel del azar (25%)** en clasificación de 4 clases. Esto evidencia empíricamente el fenómeno de barren plateaus descrito por McClean et al. (2018).

### 4. Costo computacional NISQ

El simulador clásico de circuitos cuánticos es exponencial: QSVM-14q tardó **38.7 minutos** vs 34 milisegundos del SVM clásico (factor ~70,000×). Hardware real (IBM 127q) reduciría drásticamente este overhead.

---

## ⚠️ Limitaciones y trabajo futuro

### Limitaciones del estudio

- Experimentos ejecutados en simulador clásico (StatevectorSampler), no en hardware cuántico real
- Versión de qiskit-machine-learning con callback incompatible para VQC
- Dataset de n=450 muestras (insuficiente para explotar ventaja cuántica teórica)
- Sin técnicas de mitigación de errores aplicadas

### Trabajo futuro

| Mejora | Prioridad | Impacto esperado |
|---|---|---|
| Ejecutar en **IBM Quantum hardware real** (127+ qubits) con Zero-Noise Extrapolation | 🔥 Alta | Reducir tiempo y aumentar realismo |
| Escalar a **dataset CHILI-100K** (n > 10,000) | 🔥 Alta | Explotar ventaja cuántica |
| Migrar a **qiskit ≥ 1.2** + qiskit-ml ≥ 0.8 | ⚡ Media | Resolver callback del VQC |
| Implementar **layer-by-layer training** y **Quantum Kernel Alignment** | ⚡ Media | Combatir barren plateaus |
| Explorar **Quantum Neural Networks (QNN)** | 💡 Baja | Modelo alternativo |

---

## 📚 Referencias

Las referencias completas están en el documento de tesis. Las más relevantes:

- Havlíček, V. et al. (2019). [Supervised learning with quantum-enhanced feature spaces](https://doi.org/10.1038/s41586-019-0980-2). *Nature*, 567, 209-212.
- McClean, J. R. et al. (2018). [Barren plateaus in quantum neural network training landscapes](https://doi.org/10.1038/s41467-018-07090-4). *Nature Communications*, 9, 4812.
- Cerezo, M. et al. (2021). [Variational quantum algorithms](https://doi.org/10.1038/s42254-021-00348-9). *Nature Reviews Physics*, 3, 625-644.
- Huang, H.-Y. et al. (2021). [Power of data in quantum machine learning](https://doi.org/10.1038/s41467-021-22539-9). *Nature Communications*, 12, 2631.
- Jain, A. et al. (2013). [The Materials Project](https://doi.org/10.1063/1.4812323). *APL Materials*, 1, 011002.

---

## 👤 Autor

**Froylan González Torralba**
Ingeniero en Nanotecnología · Software Engineer Jr.
Universidad Anáhuac Mayab · Diplomado en Computación Cuántica · 2026

[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/TU_USUARIO)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/TU_PERFIL)

---

## 📄 Licencia

Este proyecto está bajo licencia MIT. Ver el archivo [LICENSE](LICENSE) para más detalles.

---

<p align="center">
  <i>Si este proyecto te resulta útil, considera dejarle una ⭐ en GitHub</i>
</p>
