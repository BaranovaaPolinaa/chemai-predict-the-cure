# ChemAI: Predict the Cure

Решение хакатона НИЯУ МИФИ 2026 - ML-pipeline для прогноза противовирусной эффективности химических соединений.

**Команда 54:** Болотный Д.О., Лысенко Е.Д., Баранова П.В., Страхов И.А.

[Соревнование на Kaggle](https://www.kaggle.com/competitions/chem-ai-predict-the-cure/overview)

## Задача

По 210 химическим дескрипторам молекулы предсказать три показателя:

- **IC50 (mM)** - концентрация, подавляющая 50% активности вируса (меньше - лучше)
- **CC50 (mM)** - концентрация, токсичная для 50% клеток (больше - лучше)
- **SI** - индекс селективности (больше - лучше)

Метрика: средний RMSE по трём таргетам.

## Подход

Двухуровневый ансамбль. 
- Level-0 - 5 моделей (ExtraTrees, CatBoost, LightGBM, XGBoost, Ridge), обученных в 5-fold CV. 
- Level-1 - RidgeCV мета-модель для IC50/CC50 и медиана для SI. 

Финальный прогноз: взвешенное среднее fold-ensemble и full-train модели (0.55/0.45).

Подробнее — в ноутбуке и [презентации](ChemAI.pdf).

## Результаты

| Таргет | OOF RMSE |
|--------|----------|
| IC50, mM | 330.83 |
| CC50, mM | 449.30 |
| SI | 794.64 |
| **Mean** | **524.93** |

**Kaggle Score: 285.47**

![Kaggle score](images/leaderboard.jpg)

## Запуск

**Требования:** Python 3.10+

### 1. Клонировать репозиторий

```bash
git clone https://github.com/BaranovaaPolinaa/chemai-predict-the-cure
cd chemai-predict-the-cure
```

### 2. Создать виртуальное окружение

**macOS:**
```bash
brew install libomp
python3.10 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

**Linux:**
```bash
python3.10 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

**Windows:**
```bash
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Данные

Скачать с [Google Drive](https://drive.google.com/drive/folders/1m1PS44rF9HqIAOUZQeopU5sqwgi6YfO8?usp=sharing) и положить рядом с ноутбуком:

```
chemai-predict-the-cure/
    ChemAI_solution_stable.ipynb
    requirements.txt
    train.csv
    test.csv
    sample_submission.csv
```

### 4. Запустить ноутбук

```bash
jupyter notebook ChemAI_solution_stable.ipynb
```

Запустить все ячейки (`Run All`). Результат сохраняется в `submission_stable.csv`.

## Структура репозитория

```
ChemAI_solution_stable.ipynb   # основной ноутбук
requirements.txt               # зафиксированные версии пакетов
submission_stable.csv          # итоговые предсказания
images/leaderboard.jpg         # скриншот с позицией в рейтинге Kaggle 
```