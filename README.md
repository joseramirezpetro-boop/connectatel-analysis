# connectatel-analysis
# Análisis de Uso y Segmentación de Clientes — ConnectaTel

## Objetivo del proyecto
Analizar el comportamiento de uso de los servicios móviles (llamadas y mensajes) de **ConnectaTel** en México y Colombia, identificar valores atípicos y segmentar a los clientes por nivel de uso y edad para generar recomendaciones comerciales y de optimización de planes.

## Datasets utilizados
- **`plans.csv`**: Información de los planes actuales (precios, minutos y GB incluidos, y costos por excedentes).
- **`users_latam.csv`**: Datos demográficos y de suscripción de los clientes (edad, ciudad, fecha de registro, plan contratado).
- **`usage.csv`**: Registros de actividad/uso del servicio (tipo de evento, duración en segundos/minutos de llamada, longitud de mensajes).

## Etapas del análisis realizadas
1. **Auditoría y limpieza de datos:** Detección y tratamiento de valores centinela (`-999` en edad imputado con la mediana), caracteres inválidos (`?` en ciudad), fechas futuras en `reg_date` y valores nulos estructurales según el tipo de evento.
2. **Construcción del perfil de usuario (`user_profile`):** Integración y agregación de métricas por cliente (`cant_mensajes`, `cant_llamadas`, `cant_minutos_llamada`) y tipo de plan (`Basico` / `Premium`).
3. **Análisis exploratorio (EDA):** Histogramas con KDE comparando planes y análisis de valores atípicos mediante *boxplots* y método **IQR**, conservando los *outliers* superiores por representar usuarios reales de alto consumo (*heavy users*).
4. **Segmentación de clientes:** Creación de `grupo_uso` (`Bajo uso`, `Uso medio`, `Alto uso`) y `grupo_edad` (`Joven`, `Adulto`, `Adulto Mayor`) con `np.select` y visualización de su distribución.
5. **Análisis ejecutivo para *stakeholders*:** Conclusiones de negocio, identificación de segmentos de mayor valor y propuestas para *upselling* y paquetes de alto consumo.

## Cómo ejecutar el notebook
1. Clona el repositorio o descarga el archivo `.ipynb` (también puedes abrirlo directamente en **Google Colab**).
2. Asegúrate de tener disponibles los archivos CSV (`plans.csv`, `users_latam.csv`, `usage.csv`) en la ruta esperada por el notebook.
3. Ejecuta las celdas en orden de arriba hacia abajo (`Run All` o celda por celda) utilizando Python 3 con `pandas`, `numpy`, `matplotlib` y `seaborn`.

## Guía de reproducción
- **Reproducibilidad:** Todas las transformaciones de limpieza, agregaciones, cálculos de límites IQR y segmentaciones están codificadas dentro del notebook, por lo que volver a ejecutarlo desde la primera celda replica exactamente los resultados y gráficos obtenidos.
