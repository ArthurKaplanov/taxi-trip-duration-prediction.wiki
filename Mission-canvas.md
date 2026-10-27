# Taxi Trip Duration Prediction — Mission Canvas

## 1. Prediction Task

**Entity:** trip.

**ML task:** regression.

**Target:** длительность поездки от момента посадки пассажира до высадки.

Целевую переменную можно рассчитывать как:

```text
trip_duration = dropoff_datetime - pickup_datetime
```

или использовать поле `trip_time` после проверки согласованности с рассчитанной длительностью.

**Prediction output:**

```text
predicted_trip_duration
```

Прогноз выполняется в момент запроса поездки, когда известны предполагаемые зоны посадки и назначения.

---

## 2. Value Proposition

### Business goal

Снизить время простоя автомобилей между поездками и повысить эффективность использования автопарка за счёт более точного прогнозирования длительности поездки.

### Prediction consumer

Основной технический consumer:

```text
Dispatch / Matching Service
```

### Beneficiaries

| Beneficiary | Value |
|---|---|
| Бизнес | Повышение fleet utilization и потенциальное увеличение числа выполненных поездок |
| Водитель | Снижение времени простоя между поездками |
| Пассажир | Более точное ожидаемое время поездки и потенциальное снижение ожидания |
| Dispatch system | Более точная оценка времени освобождения водителя |

---

## 3. Decision

ML-модель не принимает решение о назначении водителя напрямую.

Prediction используется как входной сигнал для системы распределения заказов:

```text
Trip Duration Prediction
        ↓
Expected Driver Availability Time
        ↓
Dispatch / Matching Service
        ↓
Driver Assignment Decision
```

Dispatch-система принимает решение с учётом дополнительных факторов:

- доступность водителя;
- текущее и ожидаемое положение автомобиля;
- положение пассажира;
- спрос;
- доступность других водителей;
- дополнительные бизнес-правила.

---

## 4. Impact Simulation

### Overprediction

Если модель прогнозирует более длительную поездку, чем фактическая:

```text
Predicted duration > Actual duration
```

водитель может считаться занятым дольше фактического времени.

Потенциальные последствия:

- увеличение idle time;
- снижение fleet utilization;
- потеря потенциальных заказов.

### Underprediction

Если модель прогнозирует более короткую поездку, чем фактическая:

```text
Predicted duration < Actual duration
```

dispatch-система может преждевременно считать водителя доступным.

Потенциальные последствия:

- увеличение passenger waiting time;
- reassignment;
- рост вероятности отмены заказа;
- ухудшение пользовательского опыта.

### Simulation scope

На исторических данных можно оценивать:

- качество прогнозов;
- частоту underprediction и overprediction;
- величину ошибок;
- распределение ошибок по сегментам.

Полноценный business impact предполагается оценивать через dispatch simulation или A/B experiment.

---

## 5. Making Predictions

Serving выполняется в режиме **online real-time inference**.

Trigger:

```text
Trip Request → Trip Duration Service → Prediction
```

Prediction выполняется event-driven при создании запроса поездки.

### Serving requirements

Проектные требования:

- низкая latency;
- высокая availability;
- возможность горизонтального масштабирования;
- отсутствие зависимости оформления заказа от доступности ML-сервиса;
- fallback-механизм.

Проектное значение latency SLO:

```text
p95 latency ≤ 1 second
```

Serving предполагается выполнять на CPU в Kubernetes.

### Fallback

При недоступности ML-модели может использоваться статистический baseline:

```text
median_trip_duration(
    pickup_zone,
    dropoff_zone,
    time_segment
)
```

---

## 6. Data Collection

### Main dataset

Основной источник данных:

**NYC TLC High Volume For-Hire Vehicle Trip Records (HVFHV)**

Основные поля:

- `request_datetime`;
- `pickup_datetime`;
- `dropoff_datetime`;
- `PULocationID`;
- `DOLocationID`;
- `trip_time`;
- дополнительные характеристики поездки.

### Additional datasets

#### Taxi Zone Lookup Table

Используется для получения информации о Taxi Zones:

- `LocationID`;
- zone name;
- borough.

#### Taxi Zone Shapefile

Используется для получения геометрии Taxi Zones и построения географических признаков.

### Storage

Данные хранятся в S3-compatible object storage.

```text
TLC Source
    ↓
Data Ingestion
    ↓
S3 / raw
    ↓
Validation & Preprocessing
    ↓
S3 / processed
    ↓
Training
```

Данные загружаются инкрементально по временным партициям.

---

## 7. Features

### Location Features

| Feature | Описание |
|---|---|
| `PULocationID` | Зона предполагаемой посадки пассажира |
| `DOLocationID` | Зона назначения |
| `route_id` | Категориальный признак пары `pickup_zone → dropoff_zone` |
| `pickup_borough` | Borough зоны посадки |
| `dropoff_borough` | Borough зоны назначения |
| `pickup_centroid_lat` | Широта центра pickup-зоны |
| `pickup_centroid_lon` | Долгота центра pickup-зоны |
| `dropoff_centroid_lat` | Широта центра destination-зоны |
| `dropoff_centroid_lon` | Долгота центра destination-зоны |
| `centroid_distance` | Географическое расстояние между центрами pickup и dropoff zones |
| `same_zone` | Категориальный признак указывающий что `pickup_zone` и `dropoff_zone` равны |

### Time Features

| Feature | Описание |
|---|---|
| `request_hour` | Час запроса поездки |
| `day_of_week` | День недели |
| `is_weekend` | Признак выходного дня |
| `month` | Месяц |
| `season` | Сезон |
| `is_rush_hour` | Признак часа пик |

### Historical Aggregation Features

| Feature | Описание |
|---|---|
| `historical_route_duration` | Историческая типичная длительность поездок для пары зон |
| `historical_route_duration_by_hour` | Типичная длительность маршрута в соответствующий час |
| `historical_route_duration_by_weekday` | Типичная длительность маршрута для соответствующего дня недели |

### Request Features

| Feature | Описание |
|---|---|
| `hvfhs_license_num` | Идентификатор HVFHV-провайдера |
| `shared_request_flag` | Признак запроса shared ride |
| `wav_request_flag` | Признак запроса wheelchair-accessible vehicle |

### Potential External Features

В дальнейших версиях проекта могут быть добавлены:

- weather;
- traffic;
- estimated road distance;
- routing ETA;
- event-related features.

### Leakage Features

Не используются как input:

- `pickup_datetime`;
- `dropoff_datetime`;
- `trip_time`;
- фактический `trip_miles`;
- fare;
- tips;
- tolls;
- driver pay;
- другие признаки, возникающие во время или после поездки.

---

## 8. Building Models

Для MVP используется одна активная production model.

Model Registry может содержать:

- `champion`;
- `challenger`;
- исторические версии моделей.

Training pipeline:

```text
S3 Processed Data
        ↓
Feature Engineering
        ↓
Model Training
        ↓
Validation
        ↓
MLflow Tracking
        ↓
Model Registry
```

### Retraining

Основной trigger:

```text
scheduled retraining
```

Базовый вариант:

```text
monthly retraining
```

Дополнительные triggers:

- performance degradation;
- significant feature drift;
- изменение распределения данных;
- появление новой временной партиции данных.

### Compute

Training выполняется отдельной CPU job.

Возможный вариант:

```text
Kubernetes Job
```

Serving выполняется через:

```text
Kubernetes Deployment
```

с горизонтальным масштабированием.

---

## 9. Deployment Criteria

### Primary ML Metric

```text
MAE
```

### Additional Metrics

| Metric | Назначение |
|---|---|
| `RMSE` | Контроль крупных ошибок |
| `p95 absolute error` | Контроль хвостовых ошибок |
| `mean signed error / bias` | Контроль систематического завышения или занижения |
| `underprediction rate` | Частота недооценки длительности |
| `mean underprediction error` | Средний размер недооценки |

Новая модель должна:

- превосходить baseline по основной ML-метрике;
- не ухудшать guardrail metrics сверх допустимого уровня;
- успешно проходить автоматическую validation stage;
- соответствовать serving requirements.

Конкретные threshold-значения являются проектными параметрами и определяются после построения baseline.

---

## 10. Monitoring

Мониторинг делится на несколько уровней.

### Business Metrics

- idle time между поездками;
- fleet utilization;
- completed trips per active driver-hour.

### Product Metrics

- passenger waiting time;
- cancellation rate;
- reassignment rate;
- количество жалоб, связанных с задержками.

### Model Metrics

- MAE;
- RMSE;
- p95 absolute error;
- bias;
- underprediction rate;
- mean underprediction error;
- качество по временным и географическим сегментам.

### Data Metrics

- schema validation;
- missing values;
- invalid values;
- feature distributions;
- data drift;
- появление новых или редких Taxi Zones.

### System Metrics

- request rate;
- inference latency p50/p95/p99;
- error rate;
- availability;
- CPU utilization;
- memory utilization;
- pod count;
- pod restarts.

При использовании Kafka дополнительно:

- consumer lag;
- message throughput;
- failed messages;
- processing delay.

---

## 11. Project Scope

### MVP

- автоматическая загрузка данных;
- хранение raw и processed данных в S3;
- preprocessing pipeline;
- feature engineering;
- training pipeline;
- MLflow tracking;
- Model Registry;
- automated model validation;
- Docker image;
- Kubernetes deployment;
- horizontal scaling;
- online inference API;
- monitoring;
- scheduled retraining;
- automatic deployment лучшей модели.

### Possible Extensions

- traffic data;
- weather data;
- routing service;
- estimated road distance;
- quantile regression;
- asymmetric loss;
- drift-triggered retraining;
- champion/challenger deployment;
- dispatch simulation;
- A/B testing.