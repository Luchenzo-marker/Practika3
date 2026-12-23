# Анализ продуктовых гипотез интернет-сервиса

# Краткое резюме
В рамках исследования были проанализированы данные интернет-сервиса (мобильное приложение для Android/iOS). Цель-выявить паттерны поведения пользователей и найти точки роста конверсии в платную подписку. В ходе работы проверены 4 гипотезы: от борьбы с мультиаккаунтами до анализа технических сбоев. 

*Ключевые выводы:*
*   76.4% пользователей покупают подписку после использования триала.
*   Медианное время от регистрации до покупки составляет 15 дней (пик покупок приходится на 0-й и 14-15-й дни).
*   Главная техническая проблема, мешающая подписк- отказ DNS (*Failed host lookup*), зафиксировано более 300 тыс. ошибок в логах (на выборке из 200 пользователей).


# Описание данных
Для анализа использовались выгрузки из БД (PostgreSQL) и логи клиентских приложений.
*   *users.csv*-данные о пользователях (1 844 880 записей).
*   *devices.csv*-данные об устройствах (2 381 480 записей).
*   *subscribe.csv*-данные о подписках (29 046 платящих пользователей).
*   *logs.zip*-архив логов Android-приложения (формат Logcat).


# Проверка гипотез

# Гипотеза 1: Использование мультиаккаунтов для триала
*Суть:* Часть пользователей создает новые аккаунты для повторного использования триала.
*Как проверяли:* Группировали *device_identifier* и считали уникальных *user_id*.
*Результат:* Найдено 8 888 устройств с более чем 1 аккаунтом. На этих устройствах зарегистрировано 621 375 пользователей. 
![Топ устройств по мультиаккаунтам](images/multi_accounts_top10.png)
**Вывод:** Анализ показал, что поле *device_identifier* содержит модель устройства, а не серийный номер. Для точного поиска мультиаккаунтов необходимо использовать *appmetrica_device_id*. 

# Гипотеза 2: Эффективность триал-периода
*Суть:* Большинство пользователей покупают подписку только после использования бесплатного триала.
*Как проверяли:* Сравнили наличие *trial_used_at* у пользователей с активной подпиской.
*Результат:* Из 29 046 платящих пользователей *22 193 (76.4%)* сначала использовали триал, и только *6 853* купили сразу без триала.
**Вывод:** Гипотеза подтверждена. Триал -критически важный этап воронки. 

# Гипотеза 3: Скорость принятия решения о покупке
*Суть:* Пользователям нужно время (более 14 дней), чтобы распробовать сервис и купить его.
*Как проверяли:* Считали разницу в днях между *created_at* (регистрация) и *created_at* (первая подписка).
*Результат:* Медианное время до покупки — *15 дней*. Среднее — *46.8 дней*. 
![Время до покупки](images/time_to_purchase.png)
**Вывод:** Гипотеза подтверждена. Пик покупок приходится на день регистрации и на 14-15 день. Рекомендуется отправлять пуш-уведомления за 2 дня до конца триала.

# Гипотеза 4: Ошибки в логах как причина оттока
*Суть:* Типовые ошибки приводят к тому, что пользователи не могут подключиться и уходят.
*Как проверяли:* Проанализировали *logs.zip* (выборка 200 пользователей), отфильтровали логи по ключевым словам *failed*, *error*, *exception*.
*Результат:* Самая частая критическая ошибка- *Failed host lookup: 'api.pipster.win'* (более 300 тыс. раз на выборке из 200 юзеров). 
**Вывод:** Гипотеза подтверждена. Проблема с DNS блокирует работу приложения.


# Рекомендации для бизнеса
1.  *Уведомления:* Внедрить триггерные пуш-уведомления за 48 часов до окончания триала.
2.  *Техническая стабильность:* Внедрить резервные DNS-серверы в клиентское приложение, чтобы обойти блокировки провайдеров и снизить количество ошибок *Failed host lookup*.
3.  *Аналитика:* Срочно внедрить передачу уникального *appmetrica_device_id* для выявления ферм и мультиаккаунтов.




# Анализ продуктовых гипотез интернет-сервиса

## Executive Summary
Проведён анализ данных клиентского сервиса (пользователи, устройства, подписки, транзакции, логи подключений и ошибок). Проверены 4 продуктовые гипотезы. Ключевые выводы:
- *55,16%* платящих пользователей покупают тариф *без использования триала*
- В среднем для перехода а пробного периода на платный требуется *27 дней* (после очистки аномальных дат).
- Прямых доказательств мультиаккаунтинга для повторного триала нет (уникальные device-id пусты), но есть косвенные признаки: *453 trial-аккаунта* объединены общим `fcm_push_token`.
- Лимиты 500 МБ/день и 15 ГБ/мес **нельзя проверить количественно** из-за отсутствия полей объёма трафика в выгрузке; по прокси-метрикам медианный пользователь подключается 2 раза в день и активен 3 дня из 28, то есть лимит может затрагивать только 5–10% активных пользователей.


## Данные и ограничения
Использованы таблицы:
- `users.csv` (314 МБ) — профили пользователей (`trial_used_at`, `referrer_user_id`, `is_was_guest`, `appmetrica_device_id`, `ga4_client_id`, `deleted_at`);
- `devices.csv` (403 МБ) — устройства (`device_identifier`, `fcm_push_token`, `brand`, `os`);
- `subscribe.csv` (9.7 МБ) — подписки (`product_id`, `order_id`, `created_at`, `expired_time`, `disabled_at`);
- `transactions.csv` (80 МБ) — платежи (`status`, `amount`, `created_at`);
- `user_connection_logs_02_26.csv` (143 МБ) — логи подключений за февраль (`user_id`, `node_id`, `subscribe_id`, `created_at`);
- `logs.zip` (5.08 ГБ) — вложенные архивы с `vpn_error_log.txt` и `vpn_access_log.txt`.

*Ограничения:*
1. В `user_connection_logs` отсутствуют объём трафика (МБ/ГБ) и IP-адреса.
2. `appmetrica_device_id` и `appmetrica_profile_id` у trial-пользователей полностью пусты.
3. `devices.device_identifier` содержит модель устройства, а не уникальный ID.
4. Часть строк в `vpn_error_log` повреждена (не UTF-8), а логи дублируются между архивами одного пользователя.

## Проверка гипотез

### Гипотеза 1. Мультиаккаунты для повторного использования триала
- **Критерий подтверждения:** доля trial-пользователей с общим уникальным идентификатором ≥5% и/или их конверсия в оплату ниже, чем у одиночных аккаунтов.
- **Факт на данных:**
  - Всего trial-пользователей: **22 197**.
  - `appmetrica_device_id` / `appmetrica_profile_id`: **0 non-null** — прямой поиск невозможен.
  - `devices.device_identifier`: 727 групп / 20 065 аккаунтов (90,4%) — артефакт, так как это модель устройства.
  - `devices.fcm_push_token`: **202 группы** с ≥2 trial-аккаунтами, **453 аккаунта**.
  - `users.ga4_client_id`: 18 групп / 40 аккаунтов.
  - `users.referrer_user_id`: 7 рефереров с ≥2 trial-аккаунтами.
  - Гости среди trial: 3 635; удалённые аккаунты: 2 334.
- **Вердикт:** **частично подтверждена**. Для строгой проверки не хватает уникальных device-id/IP в выгрузке.

### Гипотеза 2. Лимиты бесплатного тарифа 500 МБ/день и 15 ГБ/мес
- **Критерий подтверждения:**  дневного потребления близок к 500 МБ или находятся в зоне >80% лимита.
- **Метод:** анализ таблиц трафика и логов подключений бесплатного продукта (`product_id = 5`).
- **Факт на данных:**
  - В `user_connection_logs_02_26.csv` нет полей МБ/ГБ.
  - Косвенные метрики за февраль (1 317 323 записи, 94 320 пользователей):
    - подключений на пользователя в день: медиана *2* (P90=5, P95=7, P99=11);
    - уникальных `node_id` на пользователя: медиана *1*;
    - общих `subscribe_id` на разных `user_id`.
  - Параметры триала: 72 часа, `product_id = 5`.
- *Вердикт:* *не проверена количественно по МБ/ГБ* (требуется выгрузка `remnawave_user_traffic_logs`). По прокси-метрикам ограничение может затрагивать только верхние 5–10% активных пользователей.

### Гипотеза 3. Длительность бесплатного тарифа и покупка без триала
- **Критерий подтверждения:** значимая доля платящих без триала (>30%) и/или выраженное распределение времени до оплаты.
- **Метод:** разделение пользователей на категории `A` (купили без триала), `B` (триал - оплата), `C` (триал без оплаты); расчёт медианы дней от `trial_used_at` до первой успешной оплаты.
- *Факт на данных (по `completed`-транзакциям):*
  - Платных подписок (`product_id != 5`): *5 943*; уникальных платящих: *2 402*.
  - `A` (без триала): *1 325 (55,16%)*.
  - `B` (триал - оплата): *1 077*.
  - `C` (триал без оплаты): *21 120*.
  - Конверсия триала: *4,85%*.
  - Время до первой оплаты (n = 1 028 после фильтра `days >= 0`): медиана *27 дней*, IQR 3–70 дней; пики на 0-й день (~390 чел.) и ~30-й день (~110 чел.).
  - Медианные суммы платных продуктов: `product_id = 2` — 499 ₽, `3` — 649 ₽, `4` — 1 199 ₽.
- *Вердикт:* *подтверждена*.

![Дней от начала триала до первой платной подписки](images/days_to_paid.png)

### Гипотеза 4. Паттерны поведения перед инцидентами/ошибками
- **Критерий подтверждения:** повторяемый сценарий событий с lift ошибки >2x к базовой частоте.
- **Метод:** разбор `vpn_error_log.txt` и `vpn_access_log.txt` внутри `logs.zip` (без полной распаковки архива).
- **Факт на данных:**
  - Доминирующие ошибки: `[Error] proxy/tun: connection was refused` (серии по 4–6 строк за 1–2 мс) и `[Error] app/dns: UDP:77.88.8.8:53 cannot find the pending request`.
  - Перед сбоем в `vpn_access_log.txt` идут нормальные `accepted`-соединения (`tun-in -> dnsOut/proxy`), затем фиксируется отказ туннеля/DNS и серия реконнектов.
- **Вердикт:** **подтверждена качественно**. Для точного количественного lift требуется дедупликация логов по `user_id + timestamp + message`.

## Сводная таблица вердиктов

| № | Гипотеза | Ключевая метрика / факт | Критерий | Вердикт |
|---|---|---|---|---|
| 1 | Мультиаккаунты для триала | `fcm_push_token`: 202 группы / 453 аккаунта (2,04%), конверсия 3,97% vs 4,89%; `ga4_client_id` — 18 групп; 16,4% гостей | ≥5% trial на общем ID или меньшая конверсия | Частично подтверждена (косвенно) |
| 2 | Лимиты 500 МБ/день, 15 ГБ/мес | Нет полей трафика; медиана 2 подключения/день, 3 активных дня из 28 | P90 ≈ 500 МБ или >20% дней >80% лимита | Не проверена количественно (нужны traffic logs) |
| 3 | Триал и покупка без триала | Платящих 2 402; без триала 1 325 (55,16%); конверсия триала 4,85%; медиана до оплаты 27 дн. | Доля без триала >30% и/или явный пик распределения | Подтверждена |
| 4 | Паттерны инцидентов | Серии `connection was refused` и DNS pending request после accepted-соединений | Повторяемый сценарий / lift >2x | Подтверждена качественно |

## Рекомендации
1. **Триал важен, но не является единственным входом в платёж:** 55% платящих приходят без триала. Имеет смысл сегментировать коммуникации: для пользователей без триала — прямые офферы, для trial-пользователей — напоминания на 25–30-й день.
2. **Борьба с мультиаккаунтингом требует технических идентификаторов:** внедрить сбор стабильного `device_id`/fingerprint (сейчас `appmetrica_device_id` пуст, а `device_identifier` — это модель устройства).
3. **Лимиты трафика:** перед изменением лимитов 500 МБ / 15 ГБ выгрузить `remnawave_user_traffic_logs` и проверить P90/P95 реального потребления.
4. **Стабильность VPN:** автоматически детектировать серии `connection was refused` (>3 за 2 мс) и `DNS pending request`; добавить экспоненциальный backoff при реконнектах, чтобы избежать штормов.

## Воспроизводимость
Зависимости: см. `requirements.txt` (`pandas`, `numpy`, `matplotlib`).
Основные шаги анализа приведены в ноутбуке/спойлере ниже.


# Исходный код анализа (Python / Pandas)

<details>
<summary> Нажмите здесь, чтобы развернуть код проверки гипотез</summary>
    
```
# 1. Поиск мультиаккаунтов

import pandas as pd
import matplotlib.pyplot as plt

users = pd.read_csv('/content/drive/MyDrive/data_project/users.csv', sep=';', header=None, usecols=[0, 9], names=['user_id', 'trial_used_at'])
devices = pd.read_csv('/content/drive/MyDrive/data_project/devices.csv', sep=';', header=None, usecols=[1, 2], names=['user_id', 'device_identifier'])

device_users_count = devices.groupby('device_identifier')['user_id'].nunique().reset_index()
device_users_count.rename(columns={'user_id': 'accounts_count'}, inplace=True)
multi_account_devices = device_users_count[device_users_count['accounts_count'] > 1].copy()

merged_data = pd.merge(devices, users, on='user_id', how='inner')
multi_acc_users = merged_data[merged_data['device_identifier'].isin(multi_account_devices['device_identifier'])]
multi_acc_users_trial = multi_acc_users[multi_acc_users['trial_used_at'].notna()]

print(f"Найдено устройств с более чем 1 аккаунтом: {len(multi_account_devices)}")
print(f"Всего пользователей на устройствах с мультиаккаунтами: {multi_acc_users['user_id'].nunique()}")
print(f"Из них использовали триал: {multi_acc_users_trial['user_id'].nunique()}")

top_devices = multi_account_devices.sort_values(by='accounts_count', ascending=False).head(10)
plt.figure(figsize=(10, 6))
plt.bar(range(len(top_devices)), top_devices['accounts_count'], color='salmon')
plt.title('Топ-10 устройств по количеству привязанных аккаунтов')
plt.show()

#2. Анализ триала и времени до покупки\

import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

users = pd.read_csv('/content/drive/MyDrive/data_project/users.csv', sep=';', header=None, usecols=[0, 5, 9], names=['user_id', 'registered_at', 'trial_used_at'])
subs = pd.read_csv('/content/drive/MyDrive/data_project/subscribe.csv', sep=';', header=None, usecols=[1, 4], names=['user_id', 'subscribed_at'])

subs = subs.sort_values('subscribed_at').drop_duplicates(subset=['user_id'], keep='first')
df = pd.merge(users, subs, on='user_id', how='left')

df['has_subscription'] = df['subscribed_at'].notna()
df['used_trial'] = df['trial_used_at'].notna()

total_buyers = df['has_subscription'].sum()
buyers_with_trial = df[(df['has_subscription'] == True) & (df['used_trial'] == True)]
buyers_without_trial = df[(df['has_subscription'] == True) & (df['used_trial'] == False)]

print(f"Всего пользователей с платной подпиской: {total_buyers}")
print(f"Сначала использовали триал: {len(buyers_with_trial)}")
print(f"Купили сразу без триала: {len(buyers_without_trial)}")

df_buyers = df[df['has_subscription'] == True].copy()
df_buyers['registered_at'] = pd.to_datetime(df_buyers['registered_at'], errors='coerce')
df_buyers['subscribed_at'] = pd.to_datetime(df_buyers['subscribed_at'], errors='coerce')
df_buyers = df_buyers.dropna(subset=['registered_at', 'subscribed_at'])

df_buyers['days_to_buy'] = (df_buyers['subscribed_at'] - df_buyers['registered_at']).dt.days
df_buyers = df_buyers[df_buyers['days_to_buy'] >= 0]

print(f"Медианное время до покупки: {df_buyers['days_to_buy'].median():.1f} дней")

plt.figure(figsize=(10, 5))
plot_data = df_buyers[df_buyers['days_to_buy'] <= 30]['days_to_buy']
sns.histplot(plot_data, bins=30, kde=True, color='purple')
plt.title('Сколько дней проходит от регистрации до первой покупки')
plt.show()

#3. Парсинг логов и поиск ошибок
import zipfile
import io
import re
from collections import Counter

zip_path = '/content/drive/MyDrive/data_project/logs.zip'
real_errors = []
keywords = ['failed', 'error', 'exception', 'timeout', 'refused', 'unreachable']

with zipfile.ZipFile(zip_path, 'r') as z:
    inner_zips = [f for f in z.namelist() if f.endswith('.zip')]
    sample_zips = inner_zips[:200]
    
    for inner_zip_path in sample_zips:
        try:
            inner_zip_bytes = z.read(inner_zip_path)
            inner_zip = zipfile.ZipFile(io.BytesIO(inner_zip_bytes))
            
            for log_file in inner_zip.namelist():
                if log_file.endswith('.log') or log_file == 'vpn_error_log.txt':
                    with inner_zip.open(log_file) as f:
                        content = f.read().decode('utf-8', errors='ignore')
                        for line in content.split('\n'):
                            if any(kw in line.lower() for kw in keywords):
                                real_errors.append(line.strip())
        except Exception:
            pass

cleaned_errors = []
for err in real_errors:
    cleaned = re.sub(r'\b\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}(:\d+)?\b', 'IP', err)
    cleaned = re.sub(r'\d+', 'X', cleaned)
    cleaned_errors.append(cleaned)

top_errors = Counter(cleaned_errors).most_common(10)
for err, count in top_errors:
    print(f"[{count} раз] {err[:250]}")


</details> ```


