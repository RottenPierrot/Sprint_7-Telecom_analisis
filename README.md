# Análisis de Comportamiento de Clientes — ConnectaTel

## Descripción general del proyecto
Este proyecto de análisis de datos evalúa el comportamiento de los clientes de **ConnectaTel**, una empresa de telecomunicaciones en Latinoamérica, utilizando registros hasta el **año 2024**. El objetivo es explorar, limpiar y analizar la información disponible para construir un perfil estadístico de los usuarios, detectar comportamientos atípicos (*outliers*), definir segmentos de clientes y generar recomendaciones orientadas a la retención y a la optimización o creación de planes.
---

## Datasets utilizados
* **`plans.csv`**: información del catálogo de planes actuales (precio, minutos incluidos, GB incluidos, costo por extra).
* **`users.csv`**: datos demográficos, de suscripción y ciclo de vida de los clientes (`user_id`, `first_name`, `last_name`, `age`, `city`, `reg_date`, `plan`, `churn_date`, entre otros).
* **`usage.csv`**: detalle transaccional del uso real de servicios (`id`, `user_id`, `type` con valores como `call` o `text`, `date`, `duration` en minutos de llamada y `length` en longitud/caracteres de mensaje).

## Etapas del análisis

1. **Carga y exploración:** importación de las librerías, lectura de los tres CSV y revisión de dimensiones, columnas, tipos de datos y valores no nulos.
2. **Diagnóstico de calidad:** identificación de valores faltantes, sentinels, categorías inconsistentes y fechas fuera del periodo esperado.
3. **Limpieza de datos:** sustitución del sentinel `-999` en `age` por la mediana, conversión de `?` en `city` a valores nulos, marcado como nulas de fechas fuera de rango y análisis de los nulos de `duration` y `length` según el tipo de evento.
4. **Resumen de uso por usuario:** agregación de mensajes, llamadas y minutos de llamada por `user_id`, e integración de estas métricas con la información de los clientes.
5. **Estadística descriptiva y visualización:** revisión de distribuciones y generación de histogramas para edad y métricas de uso, diferenciando por plan.
6. **Detección de valores atípicos:** uso de diagramas de caja (boxplots) y del método IQR para evaluar outliers y decidir si deben conservarse o revisarse.
7. **Segmentación de clientes:** clasificación por nivel de uso (`Bajo uso`, `Uso medio` y `Alto uso`) y por edad (`Joven`, `Adulto` y `Adulto Mayor`), seguida de visualizaciones de los segmentos.
8. **Conclusiones ejecutivas:** síntesis de problemas encontrados, características de los segmentos, patrones de consumo y oportunidades para mejorar o adaptar los planes.

## Cómo ejecutar el notebook

### Opción 1: Google Colab

1. Descarga o sube el archivo `S7 Version-Estudiante-Project-ConnectaTel.ipynb` a Google Drive.
2. En Google Drive, haz clic derecho sobre el notebook y selecciona **Abrir con → Google Colaboratory**. También puedes entrar a [Google Colab](https://colab.research.google.com/) y cargar el archivo desde la pestaña de subida.
3. Sube los tres archivos CSV al entorno de Colab y colócalos en la carpeta `/datasets/`, o modifica las rutas de `pd.read_csv()` en la primera sección para que coincidan con la ubicación real de los archivos.
4. Ejecuta las celdas en orden, desde el inicio hasta el final, usando **Entorno de ejecución → Ejecutar todas** o ejecutando cada celda individualmente.
5. Revisa las salidas, gráficos y comentarios del notebook. Algunas celdas contienen análisis y conclusiones que pueden ampliarse o actualizarse al reproducir el proyecto.

### Opción 2: Jupyter Notebook local

1. Descarga el notebook y los tres archivos CSV.
2. Asegúrate de tener Python y Jupyter instalados, además de las librerías utilizadas en el notebook: `pandas`, `seaborn` y `matplotlib`.
3. Organiza los archivos de modo que los CSV estén dentro de una carpeta `datasets/` accesible desde el entorno de ejecución, o actualiza las rutas de lectura.
4. Abre Jupyter Notebook, carga `S7 Version-Estudiante-Project-ConnectaTel.ipynb` y ejecuta las celdas en orden.

## Guía breve de reproducción

- Mantén juntos el notebook y los archivos de datos, respetando los nombres de archivo indicados.
- Verifica que los CSV se hayan cargado correctamente antes de continuar.
- Ejecuta las etapas secuencialmente: la limpieza modifica los datos que se utilizan en las agregaciones, visualizaciones y segmentaciones posteriores.
- No omitas las celdas que crean o actualizan los DataFrames derivados, especialmente el perfil de usuario (`user_profile`).
- Compara las tablas y visualizaciones generadas con los comentarios del notebook. Si cambias los datos o las reglas de limpieza, vuelve a ejecutar las celdas posteriores para que los resultados sean consistentes.
- Para reproducir los resultados, utiliza la misma versión de los datasets y conserva las reglas de limpieza y segmentación descritas en el notebook.

---

