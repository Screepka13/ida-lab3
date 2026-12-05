# Лабораторная работа №3. Понижение размерности

Анализ данных об удовлетворённости пассажиров методами PCA, t-SNE и UMAP. PCA реализован на NumPy и сравнивается с sklearn.

## Структура

- `data/dataset.csv` — исходные данные.
- `notebooks/03_dimensionality_reduction.ipynb` — расчёты и графики.
- `reports/dimensionality_report.md` — выводы.
- `requirements.txt` — библиотеки.

## Запуск

```bash
python -m pip install -r requirements.txt
```

Открыть ноутбук в PyCharm и выполнить Run All. PCA использует все данные, t-SNE и UMAP — одинаковую выборку из 5000 объектов. Графики UMAP сохранены из предыдущего запуска с теми же параметрами.
