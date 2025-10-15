# ⚙️ DEEP LEARNING PARTE 2: ¿CÓMO APRENDE LA RED?

[![Python](https://img.shields.io/badge/Python-3670A0?style=flat&logo=python&logoColor=ffdd54)](https://www.python.org/)  
[![Keras](https://img.shields.io/badge/Keras-D00000?style=flat&logo=keras&logoColor=white)](https://keras.io/)  
[![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat&logo=tensorflow&logoColor=white)](https://www.tensorflow.org/)  
[![Red Neuronal](https://img.shields.io/badge/Red%20Neuronal-5D3FD3?style=flat&logo=tensorflow&logoColor=white)](https://es.wikipedia.org/wiki/Red_neuronal_artificial)

Este proyecto se adentra en el **funcionamiento interno de una Red Neuronal (NN)** para comprender cómo se produce el aprendizaje. El objetivo es analizar y **mejorar una Red Neuronal preexistente** sin perder los pesos (o conocimientos) que ya ha adquirido, enfocándose en los elementos clave que rigen el proceso de entrenamiento.

---

## 🧠 Contenido del Proyecto

### 1️⃣ El Problema Central
El reto planteado es un **análisis de una Red Neuronal** que ya está en uso. Su entrenamiento inicial fue costoso, por lo que se requiere **mejorar sus resultados** manteniendo los **Pesos** (Weights) actuales. Esto implica una inmersión profunda en la estructura y los ajustes del modelo.

### 2️⃣ Componentes Clave de la Red Neuronal
Para optimizar el modelo, se analizan y entienden a profundidad los siguientes elementos que constituyen la Red Neuronal:

- **Hiperparámetros:** Parámetros de la arquitectura del modelo que se ajustan antes del entrenamiento.
- **Pesos y Bias (Sesgo):** Los valores que la red aprende y ajusta durante el entrenamiento.
- **Optimizadores:** Algoritmos que ajustan los Pesos y Bias, minimizando la función de pérdida.
- **Operaciones Matemáticas:** La lógica subyacente que rige el proceso de cálculo y aprendizaje.

### 3️⃣ Técnicas de Optimización
Se exploran conceptos y herramientas cruciales para refinar el entrenamiento del modelo:

- **Callbacks:** Mecanismos que permiten tomar acciones cuando ocurren ciertos eventos durante el entrenamiento.
- **Early Stop (Parada Temprana):** Un tipo de *callback* que detiene el entrenamiento automáticamente si la mejora del rendimiento se estanca, evitando el sobreajuste (overfitting).
- **Estructura del Modelo:** Se trabaja en la modificación y ajuste de la arquitectura de la red para buscar mejores resultados de precisión.

---

## 🛠️ Librerías Utilizadas

| Librería | Uso principal |
|:---:|:---:|
| **Keras** | Implementación, ajuste y entrenamiento de la Red Neuronal. |
| **TensorFlow** | Base de bajo nivel sobre la cual opera Keras. |
| **Python** | Entorno de desarrollo para la manipulación y el modelado. |

---

## 🎯 Objetivo del Proyecto
El objetivo es ir más allá de la mera implementación del Deep Learning y lograr una **comprensión a mayor profundidad de cómo la Red Neuronal aprende**. Esto incluye dominar el ajuste de los componentes internos y aplicar técnicas de optimización (como *Early Stop*) para mejorar la precisión y la eficiencia del entrenamiento.

---

## 📈 Resultados Clave
- **Análisis de Precisión:** Se utiliza la función `evaluate` para medir la precisión (accuracy) del modelo.
- **Estructura Crítica:** La estructura inicial probada no consiguió superar la evaluación base, lo que subraya la necesidad de seguir modificando y perfeccionando la arquitectura.
- **Precisión Final Observada:** En una de las evaluaciones finales se obtiene una precisión (accuracy) de aproximadamente **82.43%**.
