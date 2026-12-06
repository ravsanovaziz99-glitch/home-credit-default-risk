# home-credit-default-risk

Учебный проект по прогнозированию риска проблем с платежами. Базовая модель — логистическая регрессия.

## Как воспроизвести baseline

1. Откройте [данные соревнования Home Credit Default Risk](https://www.kaggle.com/competitions/home-credit-default-risk/data) и примите правила Kaggle. Для baseline нужен только `application_train.csv`, хотя в набор входят и другие таблицы.
2. В корне репозитория создайте папку `data/raw/` и положите в неё CSV: `data/raw/application_train.csv`. Если вы уже положили файл в `data/application_train.csv`, ноутбук по-прежнему найдёт его.
3. Установите зависимости в окружении Jupyter: `python -m pip install "pandas>=2.0" "scikit-learn>=1.2" "matplotlib>=3.6"`.
4. Откройте [ноутбук baseline](notebooks/01_home_credit_baseline.ipynb) и выполните ячейки сверху вниз. В конце ноутбука записаны метрики проверенного запуска на реальных данных.

Исходные CSV и архивы датасета не включены в Git. Получайте их через Kaggle и не добавляйте в публичные коммиты.
