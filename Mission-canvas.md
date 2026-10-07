<html>
<body>
<!--StartFragment--><!-- obsidian --><h2 data-heading="1. Prediction Task">1. Prediction Task</h2>
<p><strong>Сущность:</strong> одна поездка (<code>trip</code>).</p>
<p><strong>Тип ML-задачи:</strong> regression.</p>
<p><strong>Что предсказываем:</strong> длительность поездки от момента посадки пассажира до высадки.</p>
<p>В качестве target можно использовать:</p>
<p><code>trip_time</code> — TLC уже содержит длительность пассажирской поездки в секундах,</p>
<p>либо вычислять:</p>
<p><code>dropoff_datetime - pickup_datetime</code>.</p>
<p>Я бы на этапе EDA проверил их согласованность, а основным target затем оставил один из вариантов. В HVFHV присутствуют и <code>request_datetime</code>, и pickup/dropoff timestamps, и <code>trip_time</code>. <a href="https://www.nyc.gov/assets/tlc/downloads/pdf/data_dictionary_trip_records_hvfhs.pdf" class="external-link" target="_blank" rel="noopener nofollow" aria-label="https://www.nyc.gov/assets/tlc/downloads/pdf/data_dictionary_trip_records_hvfhs.pdf" data-tooltip-position="top">Правительство Нью-Йорка</a></p>
<p><strong>Выход модели:</strong></p>
<p><code>predicted_trip_duration</code>, например в секундах.</p>
<p>Prediction выполняется <strong>в момент запроса поездки (<code>request_datetime</code>)</strong>, когда уже известны предполагаемые pickup и destination.</p>
<p>Важно: мы не решаем <code>Pickup ETA</code>. Если приложение хочет показать время прибытия пассажира в destination, система должна объединить два прогноза:</p>
<p><code>expected pickup time + predicted trip duration → expected dropoff time</code>.</p>
<hr>
<h1 data-heading="2. Value Proposition">2. Value Proposition</h1>
<p>Непосредственный <strong>consumer ML-сервиса</strong> — <code>Dispatch / Matching Service</code>.</p>
<p>Это не основной beneficiary, а техническая система, которая использует prediction.</p>

Beneficiary | Ценность
-- | --
Бизнес | Меньше простой автомобилей, выше utilization автопарка, потенциально больше выполненных поездок
Водитель | Меньше времени между поездками
Пассажир | Более достоверное ожидаемое время поездки и потенциально меньше ожидание следующего назначенного автомобиля
Dispatch system | Более точная информация о будущем времени освобождения водителя


<p><code>Количество заказов</code> само по себе лучше не использовать как главную business metric: оно сильно зависит от общего спроса. Более полезна нормализация вроде:</p>
<p><code>completed trips / active driver-hour</code>.</p>
<p>Kafka в текущий MVP я бы <strong>не включал обязательным компонентом</strong>. Для synchronous inference она не нужна.</p>
<p>Если позже Kafka появится для event collection, feature processing или monitoring, тогда добавим:</p>
<p><code>consumer lag</code>, throughput, failed messages и т. д.</p><!--EndFragment-->
</body>
</html>## 1. Prediction Task

**Сущность:** одна поездка (`trip`).

**Тип ML-задачи:** regression.

**Что предсказываем:** длительность поездки от момента посадки пассажира до высадки.

В качестве target можно использовать:

`trip_time` — TLC уже содержит длительность пассажирской поездки в секундах,

либо вычислять:

`dropoff_datetime - pickup_datetime`.

Я бы на этапе EDA проверил их согласованность, а основным target затем оставил один из вариантов. В HVFHV присутствуют и `request_datetime`, и pickup/dropoff timestamps, и `trip_time`. [[Правительство Нью-Йорка](https://www.nyc.gov/assets/tlc/downloads/pdf/data_dictionary_trip_records_hvfhs.pdf)](https://www.nyc.gov/assets/tlc/downloads/pdf/data_dictionary_trip_records_hvfhs.pdf)

**Выход модели:**

`predicted_trip_duration`, например в секундах.

Prediction выполняется **в момент запроса поездки (`request_datetime`)**, когда уже известны предполагаемые pickup и destination.

Важно: мы не решаем `Pickup ETA`. Если приложение хочет показать время прибытия пассажира в destination, система должна объединить два прогноза:

`expected pickup time + predicted trip duration → expected dropoff time`.

---

# 2. Value Proposition

Непосредственный **consumer ML-сервиса** — `Dispatch / Matching Service`.

Это не основной beneficiary, а техническая система, которая использует prediction.

|Beneficiary|Ценность|
|---|---|
|Бизнес|Меньше простой автомобилей, выше utilization автопарка, потенциально больше выполненных поездок|
|Водитель|Меньше времени между поездками|
|Пассажир|Более достоверное ожидаемое время поездки и потенциально меньше ожидание следующего назначенного автомобиля|
|Dispatch system|Более точная информация о будущем времени освобождения водителя|

Основная бизнес-проблема:

> неточное прогнозирование продолжительности текущей поездки затрудняет планирование следующих назначений водителя.

И основная бизнес-цель проекта:

> **снизить время простоя автомобилей между поездками и повысить эффективность использования автопарка за счёт более точного прогнозирования длительности поездки.**

---

# 3. Decision

Модель **не принимает решение о назначении водителя**.

Она предоставляет информацию для другой системы:

`Trip Duration prediction`  
→ `expected driver availability time`  
→ `Dispatch / Matching`  
→ `назначать ли водителя на следующий заказ`.

Например, текущая поездка началась в `18:10`, модель прогнозирует `27 минут`.

Тогда:

`expected available ≈ 18:37`.

Dispatch может учитывать этого водителя среди кандидатов на поездки, которые хорошо согласуются с этим временем освобождения.

При этом настоящее dispatch-решение использует не только наш прогноз, но и другие факторы: положение машины, положение нового клиента, доступность других водителей, спрос и т. д.

---

# 4. Impact Simulation

Ошибки имеют **асимметричные бизнес-последствия**.

### Overprediction

`prediction = 40 min`,  
`actual = 30 min`.

Система считает водителя занятым дольше, чем он занят на самом деле.

Следствие:

`driver реально свободен → dispatch ещё считает его занятым → idle time ↑`.

### Underprediction

`prediction = 20 min`,  
`actual = 30 min`.

Dispatch может слишком рано считать водителя свободным.

Следствие:

`назначили следующий заказ → водитель ещё занят → passenger waiting time ↑ → reassignment / cancellation risk ↑`.

Поэтому одинаковые математические ошибки `±10 минут` могут иметь разную бизнес-стоимость.

### Что можем симулировать

На TLC можно хорошо оценить:

`prediction vs actual trip duration`.

Но **полноценный эффект на dispatch и idle time TLC нам не позволяет восстановить**, потому что в публичном dataset нет полной истории состояния fleet, candidate drivers и всех решений matching system.

Поэтому для проекта:

**offline:** моделируем качество прогнозов и последствия under/overprediction;

**production-like assumption:** реальный business impact проверялся бы через A/B experiment или dispatch simulator.

---

# 5. Making Predictions

Serving — **online / real-time inference**.

Триггер:

`поступил запрос поездки → вызывается Trip Duration Service`.

То есть inference event-driven, а не «каждые N минут».

Архитектурно MVP можно представить как:

`Client / Order Service`  
→ `Trip Duration API`  
→ `model`  
→ `predicted_duration`.

### Нефункциональные требования

`p95 latency ≤ 1 sec` можем взять как **проектное допущение**, а затем проверить load-тестом.

Также нужны высокая availability и горизонтальное масштабирование.

Если ML-service не отвечает, заказ не должен становиться невозможным. Нужен **fallback**, например простая статистическая оценка длительности для:

`pickup_zone + dropoff_zone + hour`.

Конкретный throughput пока TBD — его зададим позже перед нагрузочным тестированием.

Serving предполагаем на CPU в Kubernetes; GPU для такого табличного регрессора не требуется.

---

# 6. Data Collection

Основной источник теперь — **NYC TLC High Volume For-Hire Vehicle Trip Records (HVFHV)**.

Это лучше Yellow Taxi для нашей постановки, потому что здесь действительно присутствует:

`request_datetime` — момент запроса поездки,

а также `pickup_datetime`, `dropoff_datetime`, `PULocationID`, `DOLocationID` и `trip_time`. [[Правительство Нью-Йорка](https://www.nyc.gov/assets/tlc/downloads/pdf/data_dictionary_trip_records_hvfhs.pdf)](https://www.nyc.gov/assets/tlc/downloads/pdf/data_dictionary_trip_records_hvfhs.pdf)

Основные datasets проекта:

|Dataset|Для чего|
|---|---|
|**HVFHV Trip Records**|Основные обучающие примеры|
|**Taxi Zone Lookup Table**|LocationID → название зоны / borough|
|**Taxi Zone Shapefile**|Геометрия Taxi Zones; потребуется для географических признаков|

TLC публикует trip records помесячно в Parquet и указывает, что публикация обычно происходит примерно с двухмесячной задержкой. На той же странице доступны Taxi Zone lookup и shapefile. [[Правительство Нью-Йорка](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page?source=post_page-----a0a512bd00e2---------------------------------------&utm_source=chatgpt.com)](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page?source=post_page-----a0a512bd00e2---------------------------------------&utm_source=chatgpt.com)

Пайплайн данных для проекта:

`TLC source → ingestion → S3/raw → validation/preprocessing → S3/processed → training`.

База данных для исходного training dataset нам действительно не обязательна. Здесь workload аналитический: крупные неизменяемые Parquet-файлы читаются пакетно.

При очередном запуске ingestion pipeline не нужно скачивать всю историю заново — можно обнаруживать новые месячные партиции и догружать их в S3.

---

# 7. Features

Вот здесь я бы уже зафиксировал **первоначальный feature contract**.

HVFHV действительно содержит `request_datetime`, PU/DO Taxi Zones и request-related flags. TLC определяет `PULocationID` и `DOLocationID` как Taxi Zones начала и конца поездки. [[Правительство Нью-Йорка](https://www.nyc.gov/assets/tlc/downloads/pdf/data_dictionary_trip_records_hvfhs.pdf)](https://www.nyc.gov/assets/tlc/downloads/pdf/data_dictionary_trip_records_hvfhs.pdf)

|Feature|Описание|
|---|---|
|`PULocationID`|Зона, из которой пассажир собирается ехать|
|`DOLocationID`|Зона назначения|
|`route_id = PU_DO`|Категориальное представление конкретной пары origin → destination|
|`request_hour`|Час суток, когда запрошена поездка|
|`day_of_week`|День недели|
|`is_weekend`|Рабочий день / выходной|
|`month`|Месяц|
|`season`|Сезон|
|`is_rush_hour`|Признак условного часа пик|
|`pickup_borough`|Borough зоны подачи; получается через Taxi Zone metadata|
|`dropoff_borough`|Borough destination|
|`centroid_distance`|Географическое расстояние между центрами pickup и destination zones|
|`historical_route_duration`|Типичная длительность предыдущих поездок для данного PU→DO route|
|`historical_route_duration_by_hour`|Типичная историческая длительность данного маршрута в похожее время суток|
|`hvfhs_license_num`|Провайдер HVFHV как categorical feature; полезность надо проверить|
|`shared_request_flag`|Запросил ли клиент shared/pooled ride|
|`wav_request_flag`|Запросил ли пассажир wheelchair-accessible vehicle|

TLC указывает, что Taxi Zone IDs можно соединить с таблицей/геометрией зон; сами зоны приблизительно соответствуют районам NYC. [[Правительство Нью-Йорка](https://www.nyc.gov/assets/tlc/downloads/pdf/trip_record_user_guide.pdf)](https://www.nyc.gov/assets/tlc/downloads/pdf/trip_record_user_guide.pdf)

Погода, traffic и рассчитанная routing distance тоже могут стать хорошими признаками, но **это уже внешние источники**, а не TLC. Я бы оставил их для V2, чтобы MVP сначала заработал end-to-end.

### Признаки, которые использовать нельзя

Есть важный набор leakage features.

`pickup_datetime` мы узнаем только позже `request_datetime`.

`dropoff_datetime`, `trip_time`, фактический `trip_miles`, fares, tips, driver pay и т. д. появляются во время или после поездки. `trip_time` используется как target, но не как input. TLC явно определяет `trip_miles` как фактические мили пассажирской поездки. [[Правительство Нью-Йорка](https://www.nyc.gov/assets/tlc/downloads/pdf/data_dictionary_trip_records_hvfhs.pdf)](https://www.nyc.gov/assets/tlc/downloads/pdf/data_dictionary_trip_records_hvfhs.pdf)

---

# 8. Building Models

Для MVP в production нужна **одна активная модель**.

При этом в MLflow Model Registry могут одновременно существовать:

`production/champion`  
и  
`candidate/challenger`.

То есть «одна serving model» не означает «только один model artifact во всей системе».

Обучение:

`S3 processed data → feature pipeline → training → validation → MLflow → model registry`.

### Когда переобучать

Здесь теперь есть важная поправка.

Для публичного TLC source логичнее **monthly retraining**, потому что сам TLC публикует новую пачку trip data помесячно и примерно с двухмесячным лагом. [[Правительство Нью-Йорка](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page?source=post_page-----a0a512bd00e2---------------------------------------&utm_source=chatgpt.com)](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page?source=post_page-----a0a512bd00e2---------------------------------------&utm_source=chatgpt.com)

Для учебной реализации мы также можем симулировать более частые retraining runs на исторических временных партициях.

Дополнительные triggers:

`performance degradation → retraining candidate`

и

`significant data drift → investigation / possible retraining`.

Причём:

**data drift ≠ deterioration of model quality**.

Drift означает изменение распределения данных; performance degradation означает ухудшение качества prediction.

### Compute

Serving:

`Kubernetes Deployment → CPU pods → HPA`.

Training:

`Kubernetes Job` или отдельная orchestrated training job с CPU и большим memory request.

То есть training и serving не обязаны использовать одинаковые Kubernetes resources.

---

# 9. Deployment Criteria

Реальных бизнес-порогов у нас нет, поэтому они должны быть явно обозначены как **project assumptions**.

Основная offline-метрика:

**MAE**.

Дополнительные guardrails:

|Что контролируем|Метрика|
|---|---|
|Среднюю абсолютную ошибку|MAE|
|Большие ошибки|RMSE|
|Хвост распределения|p95 absolute error|
|Склонность систематически завышать/занижать|Mean signed error / bias|
|Как часто недооцениваем|Underprediction rate|
|Насколько сильно недооцениваем|Mean underprediction error|

Новая модель должна быть лучше baseline по основной метрике, но не должна неприемлемо ухудшать guardrails.

То есть:

`MAE ↓ 8%`

само по себе ещё не гарантирует deployment.

Если при этом underprediction стало значительно больше, мы дополнительно смотрим **среднюю величину underprediction и бизнес-цену этой ошибки**.

---

# 10. Monitoring

Здесь я бы уже зафиксировал пять уровней мониторинга.

|Уровень|Что мониторим|
|---|---|
|**Business**|Idle time между поездками, fleet utilization, completed trips / active driver-hour|
|**Product**|Passenger waiting time, cancellation rate, reassignment rate, жалобы на задержки|
|**Model**|MAE, RMSE, bias, p95 absolute error, underprediction rate/magnitude|
|**Data**|Schema, nulls, invalid values, distributions, feature drift, новые/редкие Taxi Zones|
|**System**|Latency p50/p95/p99, RPS, error rate, availability, CPU, memory, pod count/restarts|

`Количество заказов` само по себе лучше не использовать как главную business metric: оно сильно зависит от общего спроса. Более полезна нормализация вроде:

`completed trips / active driver-hour`.

Kafka в текущий MVP я бы **не включал обязательным компонентом**. Для synchronous inference она не нужна.

Если позже Kafka появится для event collection, feature processing или monitoring, тогда добавим:

`consumer lag`, throughput, failed messages и т. д.