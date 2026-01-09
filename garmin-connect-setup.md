# План встановлення та налаштування python-garminconnect

## Огляд

Цей план описує кроки для встановлення та налаштування бібліотеки `cyberjunky/python-garminconnect` для доступу до Garmin Connect API.

## Архітектура

```mermaid
flowchart TD
    A[Початок] --> B[Клонування репозиторію]
    B --> C[Створення віртуального середовища]
    C --> D[Встановлення PDM]
    D --> E[Встановлення залежностей]
    E --> F[Налаштування аутентифікації]
    F --> G[Запуск example.py]
    G --> H[Створення токенів]
    H --> I[Запуск demo.py]
    I --> J[Перевірка роботи API]
    J --> K[Готово до використання]
    
    style A fill:#e1f5e1
    style K fill:#e1f5e1
    style F fill:#fff4e1
    style G fill:#fff4e1
    style H fill:#fff4e1
```

## Детальний опис кроків

### Крок 1: Клонування репозиторію

Клонувати репозиторій `cyberjunky/python-garminconnect` з GitHub в окрему директорію.

**Команда:**
```bash
git clone https://github.com/cyberjunky/python-garminconnect.git
cd python-garminconnect
```

### Крок 2: Створення віртуального середовища

Створити ізольоване віртуальне середовище Python для уникнення конфліктів залежностей.

**Команда:**
```bash
python -m venv .venv --copies
```

**Активація:**
- Windows: `.venv\Scripts\activate`
- Linux/Mac: `source .venv/bin/activate`

### Крок 3: Встановлення PDM

Встановити PDM (Python Dependency Manager) для управління залежностями.

**Команда:**
```bash
pip install pdm
```

### Крок 4: Встановлення залежностей

Встановити всі необхідні залежності для запуску демо-скриптів.

**Команда:**
```bash
pdm install --group :example
```

### Крок 5: Налаштування аутентифікації

Налаштувати змінні середовища для аутентифікації в Garmin Connect.

**Варіанти налаштування:**

1. **Через змінні середовища:**
   ```bash
   set GARMIN_EMAIL=your_email@example.com
   set GARMIN_PASSWORD=your_password
   ```

2. **Через .env файл:**
   Створити файл `.env` в кореневій директорії:
   ```
   GARMIN_EMAIL=your_email@example.com
   GARMIN_PASSWORD=your_password
   ```

3. **Прямо в коді (не рекомендується для продакшену):**
   Редагувати `example.py` і ввести облікові дані безпосередньо.

### Крок 6: Запуск example.py

Запустити простий приклад для створення токенів аутентифікації.

**Команда:**
```bash
python example.py
```

**Що відбувається:**
- Скрипт виконує вхід в Garmin Connect
- Токени аутентифікації зберігаються в `~/.garminconnect`
- Токени дійсні протягом одного року

### Крок 7: Запуск demo.py

Запустити комплексне демо з доступом до 100+ API методів.

**Команда:**
```bash
python demo.py
```

**Можливості демо:**
- 12 категорій API методів
- Інтерактивне меню з навігацією
- Експорт даних в JSON
- Комплексне тестування всіх функцій

### Крок 8: Перевірка роботи API

Перевірити роботу основних функцій через демо-меню:

1. **User & Profile** - інформація про користувача
2. **Daily Health & Activity** - щоденні показники здоров'я
3. **Activities & Workouts** - тренування та розклад
4. **Training plans** - тренувальні плани

## Структура проекту

```
python-garminconnect/
├── .venv/                    # Віртуальне середовище
├── garminconnect/            # Основний модуль бібліотеки
├── example.py                # Простий приклад
├── demo.py                   # Комплексне демо
├── tests/                    # Тести
├── pyproject.toml            # Конфігурація PDM
├── .env                      # Змінні середовища (створити)
└── README.md                 # Документація
```

## Безпека

**Важливі рекомендації:**

1. **Не комітити .env файл** в репозиторій
2. **Обмежити права доступу** до токенів:
   ```bash
   chmod 700 ~/.garminconnect
   chmod 600 ~/.garminconnect/*
   ```
3. **Використовувати змінні середовища** замість жорсткого кодування паролів
4. **Токени зберігаються локально** в `~/.garminconnect`

## Подальше використання

### Запуск демо:

```bash
# Активація віртуального середовища
.venv\Scripts\activate  # Windows
# або
source .venv/bin/activate  # Linux/Mac

# Запуск демо
python demo.py
```

### Створення власних скриптів:

```python
from garminconnect import Garmin
import os

# Ініціалізація та вхід
client = Garmin(
    os.getenv("GARMIN_EMAIL"),
    os.getenv("GARMIN_PASSWORD")
)
client.login()

# Отримання даних
from datetime import date
today = date.today().strftime('%Y-%m-%d')
stats = client.get_stats(today)
print(stats)
```

## Можливі проблеми та рішення

| Проблема | Рішення |
|----------|---------|
| Помилка аутентифікації | Перевірте правильність email та пароля |
| Токени застаріли | Видаліть `~/.garminconnect` та запустіть `example.py` знову |
| Помилки імпорту | Переконайтеся, що віртуальне середовище активовано |
| PDM не встановлюється | Спробуйте `pip install --upgrade pip` перед встановленням PDM |

## Додаткові ресурси

- [GitHub репозиторій](https://github.com/cyberjunky/python-garminconnect)
- [Документація API](https://github.com/cyberjunky/python-garminconnect/blob/master/README.md)
- [Jupyter Notebook](https://github.com/cyberjunky/python-garminconnect/blob/master/reference.ipynb)
