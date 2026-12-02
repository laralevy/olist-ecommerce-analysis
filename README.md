# Análisis de datos de e-commerce – Olist

## Descripción del proyecto

Proyecto de análisis exploratorio de datos sobre el funcionamiento de Olist, una plataforma brasileña de comercio electrónico que conecta vendedores con distintos marketplaces.

El objetivo es explorar información relacionada con las ventas, los productos, los clientes y la logística para identificar patrones de comportamiento, tendencias comerciales y aspectos relevantes del proceso de entrega.

El análisis se desarrolla utilizando Python y herramientas de análisis y visualización de datos.

## Fuente de datos

Se utiliza el **Brazilian E-Commerce Public Dataset by Olist**, publicado en Kaggle.

El conjunto de datos contiene información de aproximadamente 100.000 pedidos realizados entre 2016 y 2018, incluyendo datos de órdenes, productos, clientes, vendedores, pagos, entregas y reseñas.

- Fuente: [Brazilian E-Commerce Public Dataset by Olist – Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
- Proveedor original: Olist.
- Período analizado: 2016–2018.

## Herramientas y tecnologías

- **Python:** lenguaje utilizado para el análisis.
- **Pandas:** manipulación, limpieza y análisis de datos.
- **NumPy:** operaciones y cálculos numéricos.
- **Matplotlib y Seaborn:** visualización de datos.
- **Google Colab:** entorno de desarrollo de los notebooks.

## Estructura del proyecto

El proyecto está organizado en tres notebooks, cada uno enfocado en una dimensión del análisis:

### 01. Exploración y calidad de los datos
`01_olist_data_exploration.ipynb`

- Exploración inicial de los conjuntos de datos.
- Análisis de valores faltantes y calidad de los registros.
- Identificación de inconsistencias en fechas y secuencias temporales.
- Exploración de productos, categorías, vendedores y clientes.
- Análisis de pagos, reseñas y satisfacción de los clientes.

### 02. Análisis de ventas
`02_sales_analysis.ipynb`

- Evolución temporal de los pedidos y las ventas.
- Análisis de ventas por categoría de producto.
- Distribución del valor de los pedidos.
- Comportamiento de compra y cantidad de artículos por pedido.
- Análisis de los medios de pago utilizados.

### 03. Análisis logístico
`03_logistics_analysis.ipynb`

- Análisis de los tiempos de entrega.
- Comparación entre fechas estimadas y reales.
- Identificación de entregas anticipadas y tardías.
- Distribución de los tiempos de entrega.
- Comparación del desempeño logístico entre estados de Brasil.

## Principales hallazgos

Entre los resultados obtenidos durante el análisis se destacan:

- Las categorías de belleza y salud, relojes y regalos, y cama, mesa y baño se encuentran entre las de mayor participación en el valor de las ventas.
- Aproximadamente el 90 % de los pedidos contiene un solo artículo.
- El valor promedio de los pedidos es de aproximadamente R$ 159,83.
- El tiempo promedio entre la compra y la entrega es de 12,56 días.
- Aproximadamente el 91,88 % de los pedidos entregados se recibió antes o en la fecha estimada.
- Se observan diferencias en los tiempos y porcentajes de entregas tardías entre los distintos estados brasileños.

Estos resultados corresponden a un análisis descriptivo y permiten identificar patrones y diferencias, sin establecer relaciones causales.

## Alcance del proyecto

El trabajo se centra en la exploración, preparación, análisis e interpretación de datos mediante técnicas de análisis exploratorio (EDA).

Se busca transformar datos de distintas fuentes en información útil para comprender el comportamiento comercial y logístico de la plataforma.

---

**Proyecto desarrollado con fines de aprendizaje y portfolio profesional.**
