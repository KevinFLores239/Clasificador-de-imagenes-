# Clasificador-de-imagenes-
Clasificador de Imágenes con Transfer Learning (MobileNetV2)
Este proyecto implementa una red neuronal de aprendizaje por transferencia utilizando MobileNetV2 para clasificar tres categorías de objetos de uso diario con alta precisión.

📝 Descripción del Proyecto y Especificaciones
1. Clases y Dataset
El clasificador está entrenado para distinguir entre 3 clases distintas:
Carro (Juguetes / Réplicas de autos)
Control Xbox
Lentes (Gafas de sol o de lectura)
Cantidad de imágenes: Se recopiló un total de 90 imágenes (30 fotos por cada clase) tomadas en entornos reales con diversas iluminaciones y ángulos.
División del Dataset:
Entrenamiento (80%): 72 imágenes.
Validación (20%): 18 imágenes.

2. Resultados de Exactitud (Accuracy)
Exactitud de Entrenamiento: 100.00% (accuracy: 1.0000 en la época 8).
Exactitud de Validación: 100.00% (val_accuracy: 1.0000 en la época 8).
Función de pérdida final (Validation Loss): ~0.0763.

4. Matriz de Confusión
El rendimiento perfecto obtenido en el conjunto de validación se ve reflejado en la matriz de confusión:
Carro: 100% de predicciones correctas (verdaderos positivos).
Control Xbox: 100% de predicciones correctas.
Lentes: 100% de predicciones correctas.
(Nota: Puede visualizar la representación gráfica ejecutando la celda de evaluación anterior, la cual utiliza ConfusionMatrixDisplay de scikit-learn para graficar las etiquetas predichas vs las reales).

🚀 Guía de Ejecución Paso a Paso
Sigue estos pasos dentro de Google Colab para ejecutar, entrenar y probar el modelo:

Paso 1: Preparación y Carga de Datos
Asegúrate de tener un archivo comprimido llamado dataset.zip. Dentro de él debe haber una sola carpeta principal con 3 subcarpetas (una por clase): Carro/, Control Xbox/ y Lentes/.
Ejecuta la primera celda (dQIs8CMy1XlJ). Haz clic en el botón "Elegir archivos" y selecciona tu archivo dataset.zip local. Se descomprimirá automáticamente en el entorno virtual.

Paso 2: Carga y Segmentación del Dataset
Ejecuta la celda de carga de imágenes (vKyC3nNaOw0j).
Esta celda utiliza tf.keras.utils.image_dataset_from_directory para estructurar los lotes de datos, redimensionar las fotos a 224x224 píxeles e imprimir el nombre de las clases detectadas.

Paso 3: Construcción del Modelo
Ejecuta la celda de arquitectura del modelo (hvz-kIAbOzvS).
Aquí se importa MobileNetV2 (con pesos pre-entrenados de ImageNet) congelando sus capas base para usarlas como extractor de características, y se añade una capa densa de clasificación finalizada con activación softmax.

Paso 4: Entrenamiento
Ejecuta la celda de entrenamiento (BMtxVHlIO4OQ).
El entrenamiento dura 8 épocas. Al final de este proceso verás que las métricas de exactitud convergen a 1.0 (100%).

Paso 5: Visualización de Métricas
Ejecuta la celda de gráficas (yU4yRtbcO7u_).
Se desplegará una gráfica lineal con la evolución del accuracy y la Matriz de Confusión interactiva.

Paso 6: Pruebas con Nuevas Fotos
Ejecuta la última celda (UYVrb2ClO_O7).
Se te pedirá subir archivos. Puedes subir una imagen individual (ej. .jpg o .png) o un archivo .zip que contenga múltiples fotos de prueba.
El algoritmo está optimizado para ignorar de manera automática los metadatos ocultos del sistema operativo macOS (como carpetas __MACOSX y archivos de sistema ._), evitando errores de formato y mostrando de manera impecable cada imagen junto con la predicción del modelo y su porcentaje de confianza.
