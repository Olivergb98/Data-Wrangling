# 🛒 Limpieza y Análisis de Pedidos en Instacart  
### *Proyecto inicial de preprocesamiento de datos*

## 📌 Descripción

Este proyecto marca una de mis primeras experiencias dentro del bootcamp de Ciencia de Datos. A través de un conjunto de datos simulado de la plataforma **Instacart**, el objetivo fue poner en práctica habilidades fundamentales de **Data Wrangling**: limpieza de datos, manejo de valores ausentes y duplicados, y análisis exploratorio.

La estructura puede parecer básica, ya que el foco estaba en comprender a fondo el flujo de trabajo en el preprocesamiento, más que en obtener modelos predictivos o visualizaciones sofisticadas.

## 🧾 Objetivo

- Practicar la importación, unión y limpieza de múltiples fuentes de datos.
- Desarrollar habilidades para la detección de errores comunes como duplicados y valores nulos.
- Generar un análisis inicial que permita comprender hábitos de compra de los clientes en Instacart.

## 📊 Descripción del Dataset

El conjunto contiene información de pedidos realizados por clientes, incluyendo:

- Identificadores de productos, usuarios y pedidos
- Hora del día y día de la semana en que se realizaron los pedidos
- Intervalos entre pedidos
- Nombre y tipo de los productos
- Clasificación por departamentos

El conjunto ha sido **modificado intencionalmente** para incluir errores y retos realistas.

## 🧪 Pasos del Análisis

1. **Importación y revisión de tablas**
   - Exploración inicial de los archivos `.csv`
   - Análisis del diccionario de datos
2. **Limpieza de datos**
   - Eliminación de duplicados
   - Manejo de valores nulos
   - Tipificación de columnas
3. **Unión de tablas**
   - Combinación de pedidos, productos y usuarios
4. **Análisis exploratorio**
   - Productos más populares
   - Momentos del día con más pedidos
   - Tendencias por día de la semana

## ⚙️ Herramientas utilizadas

- `pandas`
- `numpy`
- `matplotlib`, `seaborn` (en pasos posteriores)
- Jupyter Notebook

## 📁 Archivos

```
Data Wrangling.ipynb
products.csv
orders.csv
order_products.csv
departments.csv
aisles.csv
```

## 📈 Hallazgos clave

- La mayoría de los pedidos ocurren durante las primeras horas del día.
- Algunos productos son recurrentemente pedidos por los usuarios más fieles.
- La limpieza de datos es crítica para poder extraer conclusiones fiables y evitar sesgos.

## 🤔 Reflexión

Este proyecto fue un punto de partida clave para afianzar el manejo de `pandas` y la lógica detrás de transformar datos "sucios" en un formato útil para el análisis. Aunque la estructura es sencilla, sentó las bases para proyectos más complejos que desarrollé posteriormente en el bootcamp.

---

*Proyecto educativo de práctica de Data Wrangling dentro del bootcamp de Ciencia de Datos.*
