# 🛍️ Customer segmentation: KMeans vs Fuzzy C-Means

[Versión en español](README.md)

Comparison of hard and fuzzy clustering on the *Mall Customers* dataset (200 customers): gender, age, annual income and *spending score*.

## Process
1. Exploratory analysis and outlier detection
2. Gender encoding and standardisation
3. KMeans, choosing *k* with **BIC**
4. Fuzzy C-Means, choosing *k* with the **Xie-Beni** index
5. Comparison of both through a cross table

## Results
| | KMeans | Fuzzy C-Means |
|---|---|---|
| Criterion | BIC = 457.87 | Xie-Beni = 0.1853 |
| Groups chosen | **4** | **8** |
| Assignment | A single group | Degree of membership in each group |

![KMeans](images/kmeans.png)

![Fuzzy C-Means](images/fuzzy.png)

## Conclusions
- Fuzzy C-Means with 8 groups seems to **split too much**: some pairs have similar centroids in income and spending (0–2, 5–6 and 3–7).
- The membership matrix shows the uncertainty. Customer 0 belongs to its group with a degree of only 0.39.
- The charts show 2 of the 4 variables: groups that overlap may be separated by age or gender.
- Internal indices help to choose *k*, but do not replace business interpretation.

## How to run it
The notebook is set up for Google Colab and downloads the dataset. Requires scikit-learn, scikit-fuzzy, pandas, seaborn and gdown.
