# Практическая работа №1 — Извлечение количества жильцов из заявок на аренду жилья

## Требования

Используя библиотеку LangChain и модель GigaChat, разработать систему автоматического извлечения общего количества жильцов из текстовых заявок на аренду жилья.

**Основная задача:** для каждой строки файла `rental_applications_text.csv` извлечь значение `total_persons` и сравнить его с разметкой из `rental_applications_amount.csv`.

**Дополнительная опция (вариант 1):** извлечение `count_adults` и `count_children`.

## Структура проекта

```
.
├── data/
│   ├── rental_applications_text.csv      # Исходные тексты заявок
│   └── rental_applications_amount.csv    # Размеченные данные (эталон)
├── solution.ipynb                        # Jupyter Notebook с решением
├── results.csv                           # Результаты обработки
├── README.md                             # Описание проекта
└── venv/                                 # Виртуальное окружение Python
```

## Схема реализации

- **Модель:** GigaChat (базовая версия, минимальная стоимость)
- **Библиотеки:** LangChain, langchain-gigachat, Pandas, Pydantic
- **Структура вывода:** Pydantic-модель `RentalInfo` с полями `total_persons`, `count_adults`, `count_children`
- **Метод:** `llm.with_structured_output(RentalInfo)` — преобразует ответ LLM непосредственно в Pydantic-объект
- **PromptTemplate:**
  - *System message:* описание задачи — извлечь общее число жильцов, число взрослых и детей
  - *Human message:* текст заявки (`{text}`) + инструкция вернуть JSON с требуемыми полями
- **Оценка дополнительных полей:** ручная разметка 15 заявок для `count_adults` и `count_children`

## Результаты

| Метрика | Значение |
|---|---|
| Accuracy (total_persons) | **97,00%** (97/100) |
| Accuracy (count_adults, 15 образцов) | **100%** (15/15) |
| Accuracy (count_children, 15 образцов) | **100%** (15/15) |

Файл `results.csv` содержит колонки:
- `text_id` — идентификатор заявки
- `predicted_total_persons` — предсказанное количество жильцов
- `true_total_persons` — эталонное количество жильцов
- `correct` — True/False
- `predicted_count_adults` — предсказанное количество взрослых
- `predicted_count_children` — предсказанное количество детей

## Запуск

```bash
# Активация виртуального окружения
source venv/Scripts/activate   # Windows (Git Bash)
# или
venv\Scripts\activate           # Windows (Cmd)

# Запуск Jupyter Notebook
python -m jupyter notebook solution.ipynb
```

Либо выполнить все ячейки последовательно (Run All) в интерфейсе Jupyter.
