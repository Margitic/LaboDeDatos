# Laboratorio de Datos: análisis exploratorio, modelado relacional y clasificación

Trabajos prácticos de **Laboratorio de Datos** (1.er cuatrimestre 2025), Licenciatura en Ciencias de Datos, FCEN – UBA.

**Grupo Amichis Labo:** Francisco Margitic, Alessia Lourdes Lima y Katerina Lichtensztein.

| TP | Pregunta | Técnicas | Resultado principal |
|---|---|---|---|
| [TP1: Escuelas y bibliotecas populares](TP1/) | ¿Hay relación entre la cantidad de establecimientos educativos y de bibliotecas populares en cada provincia? | Limpieza y calidad de datos (GQM), modelo entidad-relación, normalización a 3FN, consultas SQL con DuckDB, visualización | Con los datos disponibles no se puede establecer una relación: no crecen proporcionalmente con la población |
| [TP2: Clasificación de Fashion-MNIST](TP2/) | ¿Se puede identificar el tipo de prenda a partir de los píxeles de la imagen? | Análisis exploratorio de imágenes, selección de atributos, KNN, árboles de decisión, validación cruzada con GridSearchCV | 96,9 % de exactitud en clasificación binaria (KNN) y 80,3 % en 10 clases (árbol de decisión) |

## TP1: Establecimientos educativos y bibliotecas populares

Se cruzaron tres fuentes de datos abiertos de Argentina: el padrón de establecimientos educativos 2022, el padrón de bibliotecas populares (CONABIP) y la población por departamento del Censo 2022.

- Se diagnosticaron problemas de calidad: valores no atómicos, nulos, códigos de localidad inconsistentes entre fuentes y columnas con un único valor.
- Se diseñó un modelo relacional en 3FN y se cargaron tablas limpias.
- Se generaron 4 reportes con SQL (DuckDB) y gráficos con matplotlib.

<img src="TP1/figuras/Graficos/Gr%C3%A1fico4.png" width="450" alt="Bibliotecas populares vs establecimientos educativos cada mil habitantes por departamento">

[Ver detalle del TP1 →](TP1/)

## TP2: Clasificación de prendas (Fashion-MNIST)

Sobre 70.000 imágenes de 28×28 píxeles de 10 tipos de prendas:

- **Clasificación binaria (remera vs. bolso) con KNN:** se eligieron píxeles a partir de la diferencia entre las imágenes promedio de cada clase. El mejor conjunto alcanzó un **96,9 %** de exactitud en test.
- **Clasificación multiclase con árboles de decisión:** se buscaron hiperparámetros con validación cruzada de 5 folds. Se obtuvo un **80,3 %** de exactitud en el conjunto held-out. La mayoría de los errores se dan entre prendas de la parte superior (camisa, remera, suéter y abrigo).

<img src="TP2/figuras/imagenes_promedio.png" width="550" alt="Imagen promedio de cada clase de Fashion-MNIST">

[Ver detalle del TP2 →](TP2/)

## Tecnologías

Python · pandas · NumPy · DuckDB (SQL) · scikit-learn · matplotlib
