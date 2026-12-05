# Анализ ипотечных решений HMDA за 2023 год

Учебный проект по анализу данных. Исследуем, какая доля положительных исходов и отказов приходится на десять организаций с наибольшим количеством записей.

## Содержание

- [Описание проекта](project_proposal.md)
- [Разведочный анализ данных (EDA)](analysis/eda.md)
- [Jupyter Notebook с кодом и выводами](analysis/eda.ipynb)
- [Карточка данных](data/card.md)
- [Исходный набор данных](data/decisions.csv)
- [Справочник организаций](data/organizations.csv)
- [Счётчики исходов в длинной форме](data/outcome_counts.csv)
- [Счётчики исходов в широкой форме](data/outcome_wide.csv)
- [Таблица ТОП-10 организаций](analysis/tables/top10_organizations.csv)

## Основные результаты

- 6 830 записей и 314 организаций (названия подвязаны из `data/organizations.csv` по ключу `(lei, activity_year)`, `unmatched = 0`).
- ТОП-10 организаций включает 2 410 записей — 35,29% датасета. Лидеры по объёму: **FIRST SAVINGS MORTGAGE CORPORATION** (420), **FIRST HOME MORTGAGE CORPORATION** (402) и **Citibank, National Association** (247).
- На ТОП-10 приходится 36,42% положительных исходов (коды 1 и 2) и 25,18% отказов (код 3).

Подробные определения показателей, таблицы, ограничения и графики приведены в [EDA](analysis/eda.md).

![Вклад ТОП-10 в общие показатели](analysis/figures/top10_contribution.png)

## Как воспроизвести анализ

Откройте `analysis/eda.ipynb` в Jupyter Notebook или Google Colab (требуются библиотеки `pandas` и `matplotlib`) и выполните все ячейки.

Ноутбук читает `data/decisions.csv` и `data/organizations.csv`, пересчитывает сводные показатели, сохраняет таблицу ТОП-10 в `analysis/tables/top10_organizations.csv` и графики в `analysis/figures/`.

## Источники и определения

Данные основаны на ипотечных записях HMDA за 2023 год по округу Колумбия. Коды исходов `action_taken` трактуются согласно официальной документации HMDA: 1 — кредит выдан; 2 — заявка одобрена, но не принята; 3 — заявка отклонена. См. [HMDA Data Fields](https://ffiec.cfpb.gov/documentation/publications/loan-level-datasets/lar-data-fields/) и [2023 Guide to HMDA Reporting](https://www.ffiec.gov/hmda/pdf/2023Guide.pdf).
