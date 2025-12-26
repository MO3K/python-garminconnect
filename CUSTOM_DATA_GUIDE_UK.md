# 📊 Категорія Custom Data - Керівництво користувача

## Огляд

Категорія **[c] Custom Data** дозволяє експортувати дані про активності з Garmin Connect у структурованому форматі для подальшого аналізу.

## Доступні опції

### [1] Export all activity splits for selected week

Експортує всі splits (laps) для всіх активностей за вибраний тиждень.

## Налаштування тижня

### Змінна `week_offset`

У класі [`Config`](demo.py:72-107) є змінна `week_offset`, яка визначає, який тиждень експортувати:

```python
# Week selection for custom data export
# 0 = current week, -1 = last week, -2 = two weeks ago, etc.
self.week_offset = 0
```

**Значення:**
- `0` - поточний тиждень (за замовчуванням)
- `-1` - минулий тиждень
- `-2` - два тижні тому
- `-3` - три тижні тому
- і так далі...

### Як змінити тиждень

Відкрийте файл [`demo.py`](demo.py:1) і змініть значення `week_offset` в класі `Config`:

```python
class Config:
    def __init__(self):
        # ... інші налаштування ...
        
        # Змініть це значення для вибору іншого тижня
        self.week_offset = -1  # Для минулого тижня
```

## Структура експортованих даних

### Шлях до файлу

Дані зберігаються за таким шляхом:

```
python-garminconnect/your_data/<РІК>/<НОМЕР_ТИЖНЯ>.json
```

**Приклад:**
- `python-garminconnect/your_data/2025/52.json` - 52-й тиждень 2025 року
- `python-garminconnect/your_data/2024/51.json` - 51-й тиждень 2024 року

### Формат JSON файлу

```json
{
  "year": 2025,
  "week_number": 52,
  "week_start": "2025-12-22",
  "week_end": "2025-12-28",
  "week_offset": 0,
  "total_activities": 5,
  "activities": [
    {
      "activity_id": 123456789,
      "activity_name": "Morning Run",
      "activity_type": "running",
      "start_time": "2025-12-25T08:00:00.0",
      "splits": [
        {
          "splitType": "LAP",
          "startTimeInSeconds": 1234567890,
          "durationInSeconds": 300,
          "distanceInMeters": 1000,
          "averageHR": 145,
          "averageSpeed": 3.33,
          ...
        },
        ...
      ]
    },
    ...
  ]
}
```

### Поля даних

| Поле | Опис |
|-------|-------|
| `year` | Рік тижня |
| `week_number` | Номер тижня (1-52) |
| `week_start` | Дата початку тижня (понеділок) у форматі ISO |
| `week_end` | Дата кінця тижня (неділя) у форматі ISO |
| `week_offset` | Використаний offset (0, -1, -2, ...) |
| `total_activities` | Загальна кількість активностей за тиждень |
| `activities` | Масив з даними про кожну активність |

#### Поля кожної активності

| Поле | Опис |
|-------|-------|
| `activity_id` | Унікальний ідентифікатор активності |
| `activity_name` | Назва активності |
| `activity_type` | Тип активності (running, cycling, etc.) |
| `start_time` | Час початку активності |
| `splits` | Масив з splits (laps) або `null` при помилці |
| `error` | Повідомлення про помилку (якщо є) |

## Використання

### Крок 1: Налаштування тижня

Відкрийте [`demo.py`](demo.py:1) і змініть `week_offset`:

```python
self.week_offset = 0  # Поточний тиждень
# або
self.week_offset = -1  # Минулий тиждень
```

### Крок 2: Запуск скрипта

```bash
cd python-garminconnect
python demo.py
```

### Крок 3: Вибір категорії

У головному меню виберіть:
```
[c] 📊 Custom Data
```

### Крок 4: Вибір опції

У меню Custom Data виберіть:
```
[1] Export all activity splits for selected week
```

### Крок 5: Перегляд результатів

Після завершення експорту ви побачите:

```
📊 Exporting activity splits for week 52 of 2025
📅 Date range: 2025-12-22 to 2025-12-28
📁 Week offset: 0 (0=current, -1=last week, etc.)
📋 Found 5 activities
  [1/5] Processing: Morning Run
      ✅ Retrieved 10 splits
  [2/5] Processing: Evening Cycling
      ✅ Retrieved 5 splits
  ...

✅ Successfully exported 5 activities
📁 File saved to: python-garminconnect/your_data/2025/52.json
📊 Total splits exported: 45
```

## Приклади використання

### Приклад 1: Експорт поточного тижня

```python
# У demo.py:
self.week_offset = 0
```

Результат: `your_data/2025/52.json`

### Приклад 2: Експорт минулого тижня

```python
# У demo.py:
self.week_offset = -1
```

Результат: `your_data/2025/51.json`

### Приклад 3: Експорт тижня з початку року

```python
# У demo.py:
self.week_offset = -51  # 52 тижні тому (якщо зараз 52-й тиждень)
```

Результат: `your_data/2025/1.json`

## Обробка помилок

Якщо для якоїсь активності не вдалося отримати splits, вона все одно буде додана до файлу з полем `error`:

```json
{
  "activity_id": 123456789,
  "activity_name": "Problematic Activity",
  "activity_type": "running",
  "start_time": "2025-12-25T10:00:00.0",
  "error": "HTTP error: 404 Not Found",
  "splits": null
}
```

## Поради

1. **Перевірте дату**: Переконайтеся, що вибраний тиждень містить активності
2. **Резервне копіювання**: Перед зміною `week_offset` зробіть резервну копію існуючих файлів
3. **Аналіз даних**: Використовуйте JSON файли для аналізу тренувань у Excel, Python або інших інструментах
4. **Автоматизація**: Ви можете створити скрипт для автоматичного експорту кількох тижнів підряд

## Часті питання

**П: Як дізнатися номер поточного тижня?**

В: Використовуйте Python:
```python
import datetime
week_number = datetime.date.today().isocalendar()[1]
print(f"Поточний тиждень: {week_number}")
```

**П: Чому файл не створюється?**

В: Переконайтеся, що:
1. У вас є активності за вибраний тиждень
2. Директорія `your_data` має права на запис
3. Ви успішно авторизувалися в Garmin Connect

**П: Як об'єднати дані з кількох тижнів?**

В: Ви можете написати скрипт для об'єднання JSON файлів або використати інструменти на кшталт `jq`:
```bash
jq -s '{week1: .[0], week2: .[1]}' week1.json week2.json > combined.json
```

## Технічні деталі

- **Тиждень починається з понеділка** згідно з ISO 8601
- **Номер тижня** розраховується за допомогою `datetime.date.isocalendar()`
- **Формат дати**: ISO 8601 (YYYY-MM-DD)
- **Кодування файлу**: UTF-8
- **Формат JSON**: з відступами 2 пробіли для читабельності

## Додаткові ресурси

- [Документація python-garminconnect](https://github.com/cyberjunky/python-garminconnect)
- [API Garmin Connect](https://connect.garmin.com/modern/)
- [ISO 8601 формат дати](https://en.wikipedia.org/wiki/ISO_8601)
