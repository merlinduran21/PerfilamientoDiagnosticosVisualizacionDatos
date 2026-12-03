# Perfilamiento, diagnóstico y visualización de datos

## 📌 Descripción del proyecto

Este proyecto analiza los registros de ventas de una empresa de Estados Unidos que vende **artículos de oficina, mobiliario y tecnología** entre **2021 y 2024**.
La empresa gana cerca del 12,5 % de lo que vende, pero ese dato no muestra si existen productos, lugares o momentos en los que la venta genera pérdidas.

El proyecto destaca el **perfilamiento y la limpieza de datos en Power Query** y la construcción de un dashboard con enfoque de **storytelling** que responde la pregunta ¿dónde, cuándo y en qué productos pierde ganancia la empresa y qué lo está causando?

---

## 🎯 Objetivos del proyecto

- Perfilar y diagnosticar la calidad de los datos de dos archivos de ventas.
- Documentar y justificar las transformaciones aplicadas en Power Query.
- Comparar ventas y utilidad por categoría, subcategoría y ciudad.
- Identificar los factores asociados a la pérdida de ganancia.
- Comunicar los hallazgos mediante un dashboard interactivo orientado a la toma de decisiones.

---

## 🗂️ Descripción de los datos

El análisis se basa en dos archivos de Excel (Dataset1 y Dataset2) con la misma estructura de 21 variables, que suman 10 084 registros.

- **Pedido** · Order ID, Order Date, Ship Date y Ship Mode
- **Cliente** · Customer ID, Customer Name y Segment
- **Ubicación** · City, State, Postal Code y Region
- **Producto** · Product ID, Category, Sub-Category y Product Name
- **Resultados** · Sales, Quantity, Discount y Profit

---

## 🧹 Perfilamiento y limpieza de datos

- Carga con el conector de carpeta y combinación de ambos archivos en una sola tabla.
- Asignación de tipos de dato con la configuración regional de inglés (Estados Unidos) para leer bien decimales y fechas.
- División de Order ID en prefijo, año y número de pedido, y simplificación de las etiquetas de Ship Mode.
- Creación de la variable City-State, porque 72 nombres de ciudad se repiten en estados distintos.
- Eliminación de Row ID y Country, que no aportaban información para el análisis.
- Eliminación de los registros con datos faltantes marcados con guion, que representaban menos del 0,1 % del total.
- Revisión de duplicados, que resultaron
