# Інструкція по створенню структурованих тренувань з цілями

## Загальна структура коду

Для створення тренувань використовуйте модуль `garminconnect.workout` з Pydantic моделями.

### Основні імпорти:
```python
from garminconnect.workout import (
    RunningWorkout, CyclingWorkout,  # Класи тренувань
    WorkoutSegment,                   # Сегмент тренування
    create_warmup_step, create_interval_step, create_recovery_step, create_cooldown_step,  # Кроки
    create_repeat_group,              # Повторення
    TargetType,                       # Типи цілей
)
```

### Структура тренування:
1. **Workout** (RunningWorkout/CyclingWorkout) - основний об'єкт
2. **WorkoutSegment** - сегмент з видом спорту
3. **WorkoutSteps** - список кроків (ExecutableStep або RepeatGroup)

## Для бігу з цілями по пульсу та темпу

### Структура тренування:
- **Розминка**: 10-15 хвилин без цілі
- **Основна частина**: Інтервали з пульсом + відновлення з темпом
- **Заминка**: 5-10 хвилин без цілі

### Налаштування цілей:

#### Пульс (TargetType.HEART_RATE):
```python
heart_rate_target = {
    "workoutTargetTypeId": TargetType.HEART_RATE,
    "workoutTargetTypeKey": "heart.rate.zone",
    "displayOrder": 2,
    "targetValueLow": 150,    # Нижня межа (уд/хв)
    "targetValueHigh": 170,   # Верхня межа (уд/хв)
}
```

#### Темп (TargetType.SPEED):
```python
pace_target = {
    "workoutTargetTypeId": TargetType.SPEED,
    "workoutTargetTypeKey": "pace",
    "displayOrder": 4,
    "targetValue": 3.33,  # Швидкість в м/с (5:00/км ≈ 3.33 м/с)
}
```

### Приклад коду:
Дивіться `running_workout_example.py`

## Для велосипеду з цілями по FTP та пульсу

### Структура тренування:
- **Розминка**: 10-20 хвилин без цілі
- **Основна частина**: Інтервали з потужністю + відновлення з пульсом
- **Заминка**: 5-15 хвилин без цілі

### Налаштування цілей:

#### FTP (TargetType.POWER):
```python
ftp_value = 250  # Ваш FTP в ватах
power_target = {
    "workoutTargetTypeId": TargetType.POWER,
    "workoutTargetTypeKey": "power.zone",
    "displayOrder": 5,
    "targetValueLow": int(ftp_value * 0.8),   # 80% FTP
    "targetValueHigh": int(ftp_value * 0.9),  # 90% FTP
}
```

#### Пульс для відновлення (TargetType.HEART_RATE):
```python
recovery_hr_target = {
    "workoutTargetTypeId": TargetType.HEART_RATE,
    "workoutTargetTypeKey": "heart.rate.zone",
    "displayOrder": 2,
    "targetValueHigh": 130,  # Максимальний пульс для відновлення
}
```

### Приклад коду:
Дивіться `cycling_workout_example.py`

## Завантаження тренування в Garmin Connect

```python
import garminconnect

# Підключення до API
api = garminconnect.Garmin("your_email@example.com", "your_password")
api.login()

# Створення тренування
workout = create_running_workout_with_targets()

# Завантаження
result = api.upload_running_workout(workout)
print(f"Тренування завантажено: {result}")
```

## Важливі зауваження

1. **Одиниці вимірювання**:
   - Пульс: уд/хв
   - Швидкість: м/с
   - Потужність: Вт

2. **Перетворення темпу**:
   - 5:00/км = 3.33 м/с
   - 4:00/км = 4.17 м/с
   - 6:00/км = 2.78 м/с

3. **FTP**: Functional Threshold Power - ваша максимальна потужність на годину. Визначте її через тест.

4. **Тестування**: Перед використанням протестуйте тренування на невеликих інтервалах.

5. **Персоналізація**: Адаптуйте зони під ваш рівень підготовки та мету тренування.