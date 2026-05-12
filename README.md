# Clasificador y Generador de Imágenes de Ropa

## Authors
Yayeshi Flores  
Ana Beatriz Simán

---

## Descripción

Este proyecto combina dos objetivos principales dentro de la visión por computador:

1. **Clasificación**: identificar la categoría de prenda a partir de una imagen.
2. **Generación**: sintetizar imágenes nuevas de ropa mediante modelos generativos.

Trabajamos con un subconjunto de las clases más representativas del dataset:

**Pants · Shirt · Shoes · T-Shirt · Longsleeve**

La idea es ver hasta qué punto los modelos son capaces de aprender la apariencia visual de cada tipo de prenda, tanto para reconocerla como para reproducirla.

---

## Pipeline del proyecto

El flujo general del trabajo sigue estos pasos:

- Carga, limpieza y análisis exploratorio (EDA) del corpus
- Modelos de clasificación (discriminativos):
  - ML clásico sobre píxeles planos: Logistic Regression y Linear SVM
  - CNN desde cero
  - CNN + Data Augmentation
  - Transfer Learning con MobileNetV2
  - Fine-tuning de MobileNetV2
- Modelos de generación (generativos):
  - Autoencoder convolucional
  - DCGAN
- Comparativa global de clasificadores y análisis de resultados

---

## Metodología

### Datos

Se usa el dataset [Clothing Dataset Full](https://www.kaggle.com/datasets/agrigorev/clothing-dataset-full) descargado directamente desde Kaggle con `kagglehub`. Tras eliminar la etiqueta `"Not sure"` y filtrar las 5 clases más frecuentes, se trabaja con un conjunto más limpio y balanceado.

---

### Clasificación

Se comparan distintos enfoques, desde modelos simples sobre píxeles aplanados hasta redes convolucionales con pesos preentrenados. Esto permite analizar qué tipo de representación captura mejor la estructura visual de las prendas.

---

### Generación

Se sintetizan imágenes condicionadas por categoría usando dos arquitecturas distintas. Se compara el rendimiento de un autoencoder convolucional, que aprende a reconstruir imágenes, frente a una DCGAN, que aprende directamente una distribución generativa.

---

### Evaluación

Para los modelos de clasificación se usan accuracy y macro-F1, junto con matrices de confusión y métricas de sensibilidad y especificidad por clase.

Para los modelos generativos la evaluación es visual: se comparan las imágenes reconstruidas o generadas con las originales del dataset y se analiza si capturan colores, formas y texturas coherentes con cada tipo de prenda.

---

## Resultados principales

En clasificación:

- **MobileNetV2 con fine-tuning** es el mejor modelo, alcanzando ~94% de accuracy y macro-F1
- **Transfer Learning congelado** obtiene ~93%, sin necesidad de ajuste adicional
- Las **CNNs desde cero** mejoran claramente sobre los baselines clásicos
- **Logistic Regression y SVM** quedan limitados al trabajar sobre píxeles aplanados; sin embargo, superan con claridad el azar (>50% sobre 5 clases)
- Las clases más confundidas entre sí son `Longsleeve`, `Shirt` y `T-Shirt`, mientras que `Pants` y `Shoes` se clasifican casi perfectamente en todos los modelos

En generación:

- El **Autoencoder** reconstruye bien colores y formas generales, pero no es capaz de generar imágenes coherentes a partir de ruido aleatorio
- La **DCGAN** aprende una distribución generativa más realista y consigue imágenes con cierta estructura visual de prendas, aunque todavía borrosas y lejos de la calidad del dataset original

---

## Conclusiones

- Los modelos preentrenados marcan una gran diferencia, especialmente cuando el dataset tiene tamaño moderado
- El estilo visual de cada categoría se puede capturar bien con CNNs, pero hay bastante solapamiento entre prendas superiores similares (camisas, camisetas, manga larga)
- Para clasificación, el transfer learning es clave: MobileNetV2 permite obtener representaciones muy ricas sin necesidad de datos masivos
- Para generación, la DCGAN muestra un comportamiento claramente más generativo que el autoencoder, aunque todavía necesitaría más datos, más épocas y mayor capacidad computacional para producir resultados de calidad real

---

## Tecnologías

- Python
- TensorFlow / Keras
- scikit-learn
- OpenCV
- scikit-image
- kagglehub

---

## Uso

Abrir el notebook principal y ejecutar las celdas en orden para reproducir el pipeline completo.

Dependencias principales:

- Python 3
- TensorFlow / Keras
- scikit-learn
- OpenCV (`opencv-python-headless`)
- scikit-image
- kagglehub
