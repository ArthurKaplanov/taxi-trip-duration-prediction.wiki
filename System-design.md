# System Design

## 1. Scope

Система прогнозирует длительность поездки такси в момент запроса поездки.

Prediction используется `Dispatch / Matching Service` как один из входных сигналов для оценки будущего времени освобождения водителя.

На текущем этапе описывается **MVP architecture**.

---

# 2. Requirements

## Functional Requirements

Система должна:

- принимать параметры поездки;
- возвращать прогноз длительности поездки;
- использовать актуальную production-модель;
- поддерживать fallback при недоступности ML prediction;
- позволять обновлять production-модель без ручного изменения serving-кода;
- сохранять информацию о predictions для последующего мониторинга качества;
- поддерживать переобучение модели:
  - по расписанию;
  - при деградации качества production-модели;
- проверять новую модель перед deployment;
- не заменять текущую production-модель, если candidate не прошёл validation.

---

## Non-Functional Requirements

### Latency

Проектное требование:

```text
p95 inference latency ≤ 1 second
```

### Throughput

Начальное проектное допущение:

```text
50 requests / minute
```

Для проверки horizontal scaling может использоваться synthetic load с большей интенсивностью.

### Availability

Prediction Service должен:

- иметь высокую доступность;
- переживать отказ одной serving replica;
- не блокировать основной бизнес-процесс при отказе ML-компонента.

### Scalability

Serving должен поддерживать горизонтальное масштабирование:

```text
traffic ↑
→ serving replicas ↑
```

### Fault Tolerance

- отказ training pipeline не должен влиять на production serving;
- неудачный retraining не должен заменять текущую production-модель;
- неуспешный deployment не должен приводить к потере работающей версии модели;
- при недоступности ML prediction должен использоваться fallback.

---

# 3. High-Level Architecture

Архитектура состоит из двух основных потоков:

1. **Serving Flow** — получение prediction в production;
2. **ML Lifecycle Flow** — данные, обучение, validation, регистрация и доставка новой модели.

```mermaid
flowchart TD

    USER[User / Client]
    DISPATCH[Dispatch / Order System]

    PRED[Prediction Service]
    FALLBACK[Fallback]
    LOGS[Prediction / Monitoring Storage]

    SOURCE[External Trip Data Source]
    DATA[Training Data Storage]
    ORCH[Workflow Orchestrator]
    TRAIN[Training Pipeline]
    VALID[Model Validation]
    REG[Model Registry / Model Storage]
    DEPLOY[Deployment Pipeline]

    MON[Model Monitoring]

    USER --> DISPATCH

    DISPATCH -->|Trip features| PRED
    PRED -->|Predicted duration| DISPATCH

    PRED -. failure .-> FALLBACK
    FALLBACK --> DISPATCH

    PRED -->|Prediction events| LOGS

    SOURCE --> DATA
    DATA --> TRAIN

    ORCH --> TRAIN

    TRAIN --> VALID

    VALID -->|Candidate accepted| REG
    VALID -->|Candidate rejected| STOP[Keep current production model]

    REG -->|Approved model| DEPLOY
    DEPLOY --> PRED

    LOGS --> MON
    MON -->|Performance degradation| ORCH

    ORCH -. Scheduled retraining .-> TRAIN
```

---

# 4. Components

## Dispatch / Order System

Внешний consumer ML-системы.

Отвечает за:

- получение запроса поездки;
- передачу признаков поездки в Prediction Service;
- получение `predicted_trip_duration`;
- использование prediction вместе с другими данными для принятия dispatch-решения.

ML-модель сама не назначает водителя.

---

## Prediction Service

Online ML-serving component.

Отвечает за:

- получение признаков поездки;
- подготовку признаков для inference;
- загрузку production-модели;
- выполнение prediction;
- возврат `predicted_trip_duration`;
- передачу информации о prediction в monitoring pipeline.

Prediction Service должен быть максимально stateless, чтобы поддерживать горизонтальное масштабирование.

---

## Fallback

Альтернативный способ получить duration estimate при недоступности основной ML-модели.

Например:

```text
median duration(
    pickup_zone,
    dropoff_zone,
    time_segment
)
```

Fallback позволяет продолжать основной бизнес-процесс даже при отказе ML-serving.

---

## Prediction / Monitoring Storage

Хранит информацию о работе модели в production.

Например:

```text
request_id
timestamp
model_version
prediction
actual_duration
```

После появления фактической длительности поездки prediction можно сравнить с actual value.

Эти данные используются для расчёта:

- MAE;
- RMSE;
- bias;
- p95 absolute error;
- underprediction metrics;
- других monitoring metrics.

---

## External Trip Data Source

Внешний источник исторических поездок.

Для проекта:

```text
NYC TLC HVFHV Trip Records
```

---

## Training Data Storage

Хранилище данных для ML lifecycle.

Содержит, например:

```text
raw data
processed data
training datasets
```

Для проекта предполагается object storage.

---

## Workflow Orchestrator

Управляет ML workflow.

Отвечает за запуск и порядок выполнения задач.

Основные triggers:

### Scheduled retraining

```text
once per week
```

### Performance degradation

```text
Model Monitoring
→ degradation detected
→ retraining workflow
```

Workflow Orchestrator не обучает модель самостоятельно — он запускает необходимые pipeline stages.

---

## Training Pipeline

Отвечает за:

- получение подготовленных данных;
- feature engineering;
- обучение candidate-модели;
- расчёт ML-метрик;
- сохранение результатов training run.

Каждая попытка обучения должна логироваться, независимо от того, станет модель production-моделью или нет.

---

## Model Validation

Отвечает за проверку candidate-модели.

Сравнивает её с текущей production-моделью по deployment criteria.

```text
Candidate
    ↓
Compare with Champion
    ↓
Deployment criteria
```

Возможны два результата:

```text
Candidate accepted
→ promotion

Candidate rejected
→ current production model remains unchanged
```

Retraining сам по себе не означает deployment.

---

## Model Registry / Model Storage

Хранит versioned model artifacts и информацию о состоянии моделей.

Позволяет различать:

```text
candidate
champion / production
historical versions
```

Model Registry является источником approved model для Deployment Pipeline.

---

## Deployment Pipeline

Отвечает за доставку одобренной модели в production.

Для MVP предполагается схема:

```text
Approved model
      +
Serving code
      ↓
Docker image
      ↓
Container Registry
      ↓
Kubernetes Deployment
      ↓
Rolling Update
```

Deployment Pipeline запускается **только после успешного model validation / promotion**.

Если новая модель не прошла validation, deployment не запускается.

---

## Model Monitoring

Контролирует качество production-модели после deployment.

Использует:

```text
prediction
+
actual outcome
```

для расчёта ML-метрик.

При существенной деградации качества может инициировать retraining workflow.

Monitoring и Workflow Orchestrator выполняют разные роли:

```text
Monitoring
→ обнаруживает проблему

Orchestrator
→ запускает процесс переобучения
```

---

# 5. Model Lifecycle

Полный жизненный цикл модели:

```text
New Data
    ↓
Training
    ↓
Candidate Model
    ↓
Validation
    ↓
Compare with Champion
    ↓
Candidate better?
    │
    ├── No
    │    ↓
    │  Stop
    │  Production model unchanged
    │
    └── Yes
         ↓
       Promote
         ↓
       Deployment Pipeline
         ↓
       New Docker Image
         ↓
       Kubernetes Rollout
         ↓
       Production Serving
```

Важно различать:

```text
Trained Model
≠
Approved Model
≠
Deployed Model
```

---

# 6. Failure Handling

## Prediction Service failure

```text
Prediction Service unavailable
→ fallback
→ business request continues
```

## Training failure

```text
Training failed
→ production serving unaffected
→ current champion remains active
```

## Candidate is worse

```text
Candidate rejected
→ no deployment
→ current champion remains active
```

## Deployment failure

```text
New version unhealthy
→ new version receives no production traffic
→ previous version continues serving
```

---

# 7. Technology Mapping

High-level architecture не зависит от конкретных технологий.

Предполагаемая реализация проекта:

| Architecture Component | Possible Implementation |
|---|---|
| Prediction Service | FastAPI |
| Training Data Storage | Yandex Object Storage / S3 |
| Workflow Orchestrator | Airflow |
| Training Pipeline | Python |
| Experiment Tracking | MLflow |
| Model Registry | MLflow Model Registry |
| Deployment Pipeline | GitHub Actions |
| Container Registry | Yandex Container Registry |
| Model Serving | Kubernetes |
| Horizontal Scaling | Kubernetes HPA |
| Monitoring | Prometheus / Grafana + ML monitoring components |

Конкретные технологии могут изменяться без изменения основных обязанностей архитектурных компонентов.