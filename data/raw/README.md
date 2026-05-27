# Raw Data

Эта папка хранит исходный датасет Online Retail из UCI Machine Learning Repository.

Данные скачиваются прямо из ноутбука:

```text
online_retail_rfm_analysis.ipynb
```

Ожидаемые файлы после выполнения первых ячеек:

- `online_retail.zip`
- `Online Retail.xlsx`

Ноутбук читает XLSX через `pandas` + `openpyxl`.

Файлы данных не добавляются в git, чтобы репозиторий оставался легким.
