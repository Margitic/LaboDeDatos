# TP2: Clasificación de prendas con Fashion-MNIST

**Objetivo:** identificar el tipo de prenda a partir de los píxeles de una imagen, aplicando lo visto en clase sobre clasificación, selección de modelos y validación cruzada.

## Dataset

[Fashion-MNIST](https://github.com/zalandoresearch/fashion-mnist) tiene 70.000 imágenes en escala de grises de 28×28 píxeles (784 atributos) y 10 clases balanceadas de 7.000 imágenes cada una: remera, pantalón, suéter, vestido, abrigo, sandalia, camisa, zapatilla, bolso y botita.

## Análisis exploratorio

Se calcularon la imagen promedio y la desviación estándar de cada clase. Las prendas están centradas, así que los píxeles de los bordes casi no aportan información. Los píxeles útiles son los que más difieren entre clases.

<img src="figuras/imagenes_promedio.png" width="600" alt="Imagen promedio de cada clase">

## Clasificación binaria: remera vs. bolso (KNN)

- Se usaron 14.000 imágenes, separadas en 80 % para entrenamiento y 20 % para test, manteniendo el balance de clases.
- Los píxeles se eligieron a partir del mapa de diferencias entre las imágenes promedio de ambas clases. Se compararon con conjuntos de píxeles al azar y con combinaciones de los dos.
- Se probaron valores de k entre 1 y 20. Con k < 3 había sobreajuste, así que se descartaron.

| Conjunto de atributos | Mejor k | Exactitud test | Exactitud train |
|---|---|---|---|
| Conjunto 1 (4 píxeles elegidos) | 7 | 94,1 % | 95,0 % |
| Conjunto 2 (10 píxeles elegidos) | 8 | 95,8 % | 96,7 % |
| Conjunto 3 (8 píxeles al azar) | 11 | 93,3 % | 94,4 % |
| Conjunto 2 + 3 píxeles al azar | 8 | 96,1 % | 97,1 % |
| **Unión de conjuntos 2 y 3** | **6** | **96,9 %** | **97,7 %** |

Para elegir atributos importa tanto la calidad de los píxeles como la cantidad.

## Clasificación multiclase: 10 prendas (árbol de decisión)

- Los datos se dividieron en 80 % para desarrollo y 20 % para *held-out*.
- Se hizo una búsqueda de hiperparámetros con `GridSearchCV` y validación cruzada de 5 folds sobre `max_depth`, `min_samples_split`, `min_samples_leaf` y `max_features`.
- **Modelo final:** `max_depth=10`, `min_samples_split=10`, `min_samples_leaf=4` y `max_features=0.5`. Se eligió `max_features=0.5` porque tiene menos brecha entre train y test que usar todos los atributos, con una exactitud casi igual.
- **Exactitud en held-out: 80,3 %.**

<img src="figuras/matriz_confusion.png" width="450" alt="Matriz de confusión del conjunto held-out">

Los errores se concentran en prendas parecidas entre sí. Las de la parte superior (camisa, remera, suéter y abrigo) se confunden mucho: por ejemplo, el 20,9 % de los suéteres se clasificó como abrigo y el 18,5 % de las camisas como remera. Lo mismo pasa con el calzado (sandalia, zapatilla y botita). Camisa es la clase con peores métricas.

**Mejora posible:** usar atributos más elaborados que los píxeles sueltos, como la relación entre el ancho y el largo de la prenda o la presencia de la tira de un bolso.

El análisis completo está en el [informe (PDF)](informe.pdf).

## Cómo ejecutarlo

1. Instalar las dependencias:
   ```bash
   pip install pandas numpy matplotlib duckdb scikit-learn
   ```
2. Guardar el dataset de la consigna como `Fashion-MNIST.csv` en esta carpeta. No se incluye en el repo por su tamaño.
3. Ejecutar `python codigoCompleto.py`.

**Nota:** en el código, la búsqueda de hiperparámetros excluye `max_features=None`, así que el gráfico n.° 5 del informe no se genera tal cual. Para obtenerlo, hay que volver a agregar `None` a las opciones del grid search.
