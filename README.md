# Військова класифікація повідомлень Telegram

## Завдання
Бінарна класифікація повідомлень з Telegram каналів: визначення наявності військового досвіду (0 - ні, 1 - так).

## Архітектура моделі

**TF-IDF + Logistic Regression**

### Препроцесинг
- Очистка тексту від спецсимволів, емодзі, залишаються лише літери
- Словник з 78 військових ключових слів (українською + російською)

### Features
**Текстові:**
- TF-IDF векторизація (max_features=10000, ngrams=1-3, min_df=2, max_df=0.95)

**Ручні:**
- Кількість військових термінів у тексті
- Довжина тексту

### Модель
- **Logistic Regression** з GridSearch по параметрах: C, class_weight, solver
- Комбінація TF-IDF + ручних features через scipy.sparse.hstack

## Результати
- Public Leaderboard: 76.7%

## Запуск

```bash
pip install -r requirements.txt
jupyter notebook main.ipynb
```

Виконайте всі комірки по порядку. Результат у `data/submission.csv`.

## Структура файлів
```
├── main.ipynb              # Основний ноутбук
├── data/
│   ├── train.csv          # Тренувальні дані
│   ├── to_answer.csv      # Тестові дані
│   └── submission.csv     # Результати
├── requirements.txt
└── README.md
```

## Метрика
F1-score для класу 1 (наявність військового досвіду)
