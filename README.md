# Clasificador-de-imagenes-
📋 Clasificador de Imágenes con Transfer Learning (MobileNetV2)
Este proyecto es un clasificador de imágenes diseñado para reconocer tres objetos cotidianos (Control Xbox, Carro, y Lentes) utilizando redes neuronales convolucionales profundas y transferencia de aprendizaje (Transfer Learning) con la arquitectura MobileNetV2 en TensorFlow.

🚀 ¿Cómo ejecutar este programa paso a paso?
Sigue estos pasos en orden secuencial dentro de este cuaderno para entrenar el modelo y probarlo con tus propias imágenes:

Paso 1: Carga y descompresión de los datos de entrenamiento
Ve a la celda # subir tu dataset.zip... y ejecútala.
Se abrirá un botón que dice "Elegir archivos". Sube el archivo dataset.zip que contiene las carpetas organizadas de las clases (Carro, Control Xbox, Lentes).
La celda descomprimirá automáticamente las imágenes en la carpeta local /content/dataset.

Paso 2: Cargar el dataset en TensorFlow
Ejecuta la celda # cargar las imágenes ---.
Verás un resumen impreso que confirma que se cargaron las 90 imágenes, divididas en un 80% (72 fotos) para entrenar y un 20% (18 fotos) para validar.

Paso 3: Construcción del modelo (Transfer Learning)
Ejecuta la celda # crear el modelo (transfer learning con MobileNetV2)....
Se descargará la red MobileNetV2 pre-entrenada con ImageNet (sin la capa final de salida) y se acoplará a una capa densa adaptada al número de clases de tu proyecto.
Paso 4: Entrenamiento del Modelo
Ejecuta la celda # entrenar ---.
Verás correr las épocas de entrenamiento (8 épocas). Observa cómo aumenta la métrica accuracy y val_accuracy hasta rozar el 100%.

Paso 5: Evaluación de resultados
Ejecuta la celda # gráfica y matriz de confusión ---.
Esto generará:
Una gráfica de la evolución de la exactitud de entrenamiento contra validación.
Una Matriz de Confusión que muestra con precisión si el modelo clasificó correctamente cada tipo de imagen durante la validación.

Paso 6: Probar con fotos NUEVAS en un archivo ZIP
Ejecuta la celda # probar con 5 fotos NUEVAS....
Haz clic en "Elegir archivos" y sube un archivo ZIP (ej. Pruebas.zip) o fotos individuales sueltas.
El script descomprimirá las fotos de forma segura, ignorará archivos basura generados por sistemas operativos (como __MACOSX o .DS_Store) y mostrará cada imagen en pantalla con la predicción del modelo y su porcentaje de confianza.


🛠️ Requisitos del Dataset (.zip)
Si deseas entrenar el modelo con tus propias imágenes en el futuro, asegúrate de que el archivo .zip tenga la siguiente estructura interna:

dataset.zip
 └── dataset/
      ├── Carro/           --> (30 imágenes)
      ├── Control Xbox/    --> (30 imágenes)
      └── Lentes/          --> (30 imágenes
