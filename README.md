# 🛍️ Segmentación de clientes: KMeans vs Fuzzy C-Means

[English version](README.en.md)

Comparación de agrupamiento duro y difuso sobre el dataset *Mall Customers* (200 clientes): género, edad, ingresos anuales y *spending score*.

## Proceso
1. Análisis exploratorio y detección de outliers
2. Codificación del género y estandarización
3. KMeans, eligiendo *k* con **BIC**
4. Fuzzy C-Means, eligiendo *k* con el índice **Xie-Beni**
5. Comparación de ambos mediante tabla cruzada

## Resultados
| | KMeans | Fuzzy C-Means |
|---|---|---|
| Criterio | BIC = 457,87 | Xie-Beni = 0,1853 |
| Grupos elegidos | **4** | **8** |
| Asignación | Un único grupo | Grado de pertenencia a cada grupo |

![KMeans](images/kmeans.png)

![Fuzzy C-Means](images/fuzzy.png)

## Conclusiones
- Fuzzy C-Means con 8 grupos parece **dividir demasiado**: hay parejas con centroides parecidos en ingresos y gasto (0–2, 5–6 y 3–7).
- La matriz de pertenencia muestra la incertidumbre. El cliente 0 pertenece a su grupo con un grado de solo 0,39.
- Los gráficos enseñan 2 de las 4 variables: grupos solapados pueden estar separados por edad o género.
- Los índices internos ayudan a elegir *k*, pero no sustituyen la interpretación de negocio.

## Ejecución
El notebook está preparado para Google Colab y descarga el dataset. Requiere scikit-learn, scikit-fuzzy, pandas, seaborn y gdown.
