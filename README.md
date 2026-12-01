# Análisis de Comportamiento de Clientes — ConnectaTel

## Descripción general del proyecto
Este proyecto de análisis de datos evalúa el comportamiento de los clientes de **ConnectaTel**, una empresa de telecomunicaciones en Latinoamérica, utilizando registros hasta el **año 2024**. El objetivo es explorar, limpiar y analizar la información disponible para construir un perfil estadístico de los usuarios, detectar comportamientos atípicos (*outliers*), definir segmentos de clientes y generar recomendaciones orientadas a la retención y a la optimización o creación de planes.
0...............
---

## Datasets utilizados
* **`plans.csv`**: información del catálogo de planes actuales (precio, minutos incluidos, GB incluidos, costo por extra).
* **`users.csv`**: datos demográficos, de suscripción y ciclo de vida de los clientes (`user_id`, `first_name`, `last_name`, `age`, `city`, `reg_date`, `plan`, `churn_date`, entre otros).
* **`usage.csv`**: detalle transaccional del uso real de servicios (`id`, `user_id`, `type` con valores como `call` o `text`, `date`, `duration` en minutos de llamada y `length` en longitud/caracteres de mensaje).

---

