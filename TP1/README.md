# TP1: Establecimientos educativos y bibliotecas populares en Argentina

**Pregunta:** ¿existe una relación entre la cantidad de establecimientos educativos y la cantidad de bibliotecas populares en cada provincia y, si existe, qué describe?

## Fuentes de datos

- Padrón oficial de establecimientos educativos 2022
- Padrón de bibliotecas populares (CONABIP, actualizado a 2023)
- Población por departamento y edad, Censo 2022

## Proceso

1. **Calidad de datos.** Se analizaron las fuentes originales y se encontraron varios problemas:
   - Ninguna fuente cumple la 1FN, por ejemplo hay celdas con varios teléfonos o mails.
   - Hay valores nulos.
   - Algunas columnas tienen el mismo valor en todas las filas.
   - Los códigos de localidad no coinciden entre fuentes.
   - Las fuentes tienen fechas de actualización distintas.

   Para medir la calidad se usó el enfoque **GQM (Goal-Question-Metric)**. Por ejemplo, el 2,1 % de las bibliotecas no tiene fecha de fundación.
2. **Modelado.** Se diseñó un diagrama entidad-relación y un modelo relacional en **tercera forma normal**, con las tablas `BP`, `DEPARTAMENTO`, `EE`, `MAILS`, `NIVELES` y `NIVELES_EN_EE`.
3. **Limpieza y decisiones.** Se tomaron varias decisiones:
   - Las comunas de CABA se unificaron en un solo departamento, porque así figuran en el padrón de bibliotecas.
   - Se corrigieron los ids de Río Grande y Ushuaia en el padrón de población.
   - Tolhuin se integró a Río Grande, porque las demás fuentes no la registran como departamento propio.
4. **Reportes SQL (DuckDB).** Se armaron 4 reportes:
   - Establecimientos por nivel educativo en cada departamento.
   - Bibliotecas fundadas desde 1950.
   - Bibliotecas, establecimientos y población por departamento.
   - Dominio de mail más frecuente en las bibliotecas.
5. **Visualización** con matplotlib.

<p>
<img src="figuras/Graficos/Gr%C3%A1fico1.png" width="420" alt="Bibliotecas populares por provincia">
<img src="figuras/Graficos/Gr%C3%A1fico3.png" width="420" alt="Distribución de establecimientos educativos por departamento según provincia">
</p>

## Conclusión

Con los datos disponibles **no se puede establecer una relación** entre ambas variables. Buenos Aires, Santa Fe y Córdoba encabezan las dos cantidades, pero el patrón no se repite en el resto del país. Por ejemplo, CABA tiene muchos más establecimientos educativos que La Pampa, y sin embargo menos bibliotecas populares. Tampoco hay un crecimiento proporcional con la población.

El análisis completo está en el [informe (PDF)](INFORME.pdf).

## Estructura

```
TP1/
├── INFORME.pdf
├── proyecto/
│   ├── TP.py                 # Script principal: limpieza, modelo, consultas SQL y gráficos
│   ├── TablasOriginales/     # Fuentes de datos sin modificar
│   ├── TablasModelo/         # Tablas del modelo relacional (CSV)
│   ├── ConsultasSQL/         # Resultado de las 4 consultas (CSV)
│   └── Anexo/
├── codigos/                  # Fragmentos separados: métricas GQM y gráficos
└── figuras/                  # Gr%C3%A1ficos y diagramas (DER, modelo relacional)
```

## Cómo ejecutarlo

```bash
pip install pandas duckdb matplotlib numpy openpyxl
python TP1/proyecto/TP.py
```

El script lee los datos desde las carpetas que están junto a `TP.py`. Por su tamaño, el padrón de población del Censo 2022 no está incluido: `TablasOriginales/padron_poblacion.xlsx` es un archivo vacío que hay que reemplazar por el de la consigna para volver a correr la limpieza. Las tablas del modelo y los resultados de las consultas ya están en `TablasModelo/` y `ConsultasSQL/`, así que se pueden consultar sin ejecutar nada.
