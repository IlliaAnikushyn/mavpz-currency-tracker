# Sequence-діаграми: «Дізнатися про подію з курсом»

Побудовано за [spec.md](spec.md), по одній діаграмі на сценарій із [Завдання 2](../task2/requirements.md).

## S1. Подія сталася за одноразовою підпискою

```mermaid
sequenceDiagram
    participant SC as Scheduler
    participant RS as RateService
    participant CG as CoinGecko
    participant SS as SubscriptionService
    participant NS as NotificationService
    participant DB as Database
    participant TG as Telegram

    SC->>+RS: updateRates()
    RS->>+CG: getPrices(codes)
    CG-->>-RS: курси
    RS->>+DB: saveRate(currencyId, value, sourceId)
    DB-->>-RS: rate
    RS->>+SS: checkSubscriptions(rate)
    SS->>+DB: findActiveSubscriptions(currencyId)
    DB-->>-SS: підписки
    loop кожна активна підписка
        SS->>+DB: getRates(currencyId, period)
        DB-->>-SS: курси за період
        SS->>SS: isConditionMet(subscription, rates)
        opt умова виконана і сповіщати можна
            SS->>+NS: createNotification(subscription, rate)
            NS->>+DB: saveNotification("очікує")
            DB-->>-NS: notification
            NS-->>-SS: notification
            opt підписка одноразова
                SS->>+DB: setSubscriptionStatus("вимкнена")
                DB-->>-SS: ok
            end
            SS->>+NS: sendNotification(notification)
            NS->>+DB: getUserWithDisplayCurrency(userId)
            DB-->>-NS: telegram_id, валюта показу
            NS->>+TG: sendMessage(telegramId, text)
            TG-->>-NS: 200 OK
            NS->>+DB: setNotificationStatus("надіслано")
            DB-->>-NS: ok
            NS-->>-SS: надіслано
        end
    end
    SS-->>-RS: перевірено
    RS-->>-SC: оновлено
```

## S2. Умова виконана, але сповіщати ще не потрібно

```mermaid
sequenceDiagram
    participant RS as RateService
    participant SS as SubscriptionService
    participant NS as NotificationService
    participant DB as Database

    RS->>+SS: checkSubscriptions(rate)
    SS->>+DB: findActiveSubscriptions(currencyId)
    DB-->>-SS: підписка «BTC вище 100 000», пауза 1 година
    SS->>SS: isConditionMet(subscription, rate)
    SS->>+DB: getLastNotification(subscriptionId)
    DB-->>-SS: останнє сповіщення
    alt пауза ще триває
        SS->>SS: skip("пауза")
    else пауза минула
        SS->>+DB: getRatesSince(currencyId, lastNotification)
        DB-->>-SS: курси після сповіщення
        alt ціна не поверталася нижче порогу
            SS->>SS: skip("про це вже писали")
        else ціна поверталася нижче порогу
            SS->>+NS: createNotification(subscription, rate)
            NS-->>-SS: notification, далі як у S1
        end
    end
    SS-->>-RS: перевірено
```

## S3. Джерело курсів недоступне

```mermaid
sequenceDiagram
    participant SC as Scheduler
    participant RS as RateService
    participant CG as CoinGecko
    participant SS as SubscriptionService
    participant NS as NotificationService
    participant DB as Database
    participant TG as Telegram

    loop щохвилини, доки CoinGecko не відповість
        SC->>+RS: updateRates()
        RS->>+CG: getPrices(codes)
        CG-->>-RS: помилка або 10 секунд без відповіді
        RS->>+DB: getSourceState(sourceId)
        DB-->>-RS: час останнього курсу, warned_at
        opt минуло понад 10 хвилин і warned_at порожнє
            RS->>+SS: findUsersToWarn(sourceId)
            SS->>+DB: findUsersWithActiveSubscriptions(sourceId)
            DB-->>-SS: користувачі
            SS-->>-RS: користувачі
            RS->>+NS: warnUsers(users, sourceName)
            loop кожен користувач
                NS->>+TG: sendMessage(telegramId, "курс тимчасово не оновлюється")
                TG-->>-NS: 200 OK
            end
            NS-->>-RS: попереджено
            RS->>+DB: setWarnedAt(sourceId, now)
            DB-->>-RS: ok
        end
        RS-->>-SC: джерело недоступне
    end
```

## S4. Користувач заблокував бота

```mermaid
sequenceDiagram
    participant RS as RateService
    participant SS as SubscriptionService
    participant NS as NotificationService
    participant DB as Database
    participant TG as Telegram

    RS->>+SS: checkSubscriptions(rate)
    SS->>SS: isConditionMet(subscription, rates)
    SS->>+NS: createNotification(subscription, rate)
    NS->>+DB: saveNotification("очікує")
    DB-->>-NS: notification
    NS-->>-SS: notification
    SS->>+NS: sendNotification(notification)
    NS->>+TG: sendMessage(telegramId, text)
    TG-->>-NS: відповідь
    alt 403: бота заблоковано
        NS->>+DB: setNotificationStatus("не доставлено")
        DB-->>-NS: ok
    else 200 OK
        NS->>+DB: setNotificationStatus("надіслано")
        DB-->>-NS: ok
    else інша помилка
        NS->>NS: keepPending(), далі як у S5
    end
    NS-->>-SS: результат
    opt результат «бота заблоковано»
        SS->>+DB: disableAllSubscriptions(userId)
        DB-->>-SS: підписки вимкнено, не видалено
    end
    SS-->>-RS: перевірено
```

## S5. Telegram тимчасово не приймає повідомлення

```mermaid
sequenceDiagram
    participant SC as Scheduler
    participant SS as SubscriptionService
    participant NS as NotificationService
    participant DB as Database
    participant TG as Telegram

    loop щохвилини
        SC->>+NS: retryPendingNotifications()
        NS->>+DB: findPendingNotifications()
        DB-->>-NS: сповіщення зі статусом «очікує»
        loop кожне сповіщення
            alt створене понад 1 годину тому
                NS->>+DB: setNotificationStatus("не доставлено")
                DB-->>-NS: ok
            else створене не більше години тому
                NS->>+TG: sendMessage(telegramId, text)
                TG-->>-NS: відповідь
                alt 200 OK
                    NS->>+DB: setNotificationStatus("надіслано")
                    DB-->>-NS: ok
                else 403: бота заблоковано
                    NS->>+DB: setNotificationStatus("не доставлено")
                    DB-->>-NS: ok
                else інша помилка або 10 секунд без відповіді
                    NS->>NS: keepPending()
                end
            end
        end
        NS-->>-SC: хто заблокував бота
        opt є такі користувачі
            SC->>+SS: disableAllSubscriptions(userIds)
            SS->>+DB: setSubscriptionStatus("вимкнена")
            DB-->>-SS: ok
            SS-->>-SC: вимкнено
        end
    end
```

## S6. Джерело курсів знову працює

```mermaid
sequenceDiagram
    participant SC as Scheduler
    participant RS as RateService
    participant CG as CoinGecko
    participant SS as SubscriptionService
    participant NS as NotificationService
    participant DB as Database
    participant TG as Telegram

    SC->>+RS: updateRates()
    RS->>+CG: getPrices(codes)
    CG-->>-RS: курси
    RS->>+DB: saveRate(currencyId, value, sourceId)
    DB-->>-RS: rate
    RS->>+DB: getSourceState(sourceId)
    DB-->>-RS: warned_at
    opt warned_at заповнене
        RS->>+SS: findUsersToWarn(sourceId)
        SS->>+DB: findUsersWithActiveSubscriptions(sourceId)
        DB-->>-SS: користувачі
        SS-->>-RS: користувачі
        RS->>+NS: notifyRecovered(users, sourceName)
        loop кожен користувач
            NS->>+TG: sendMessage(telegramId, "курс знову оновлюється")
            TG-->>-NS: 200 OK
        end
        NS-->>-RS: повідомлено
        RS->>+DB: clearWarnedAt(sourceId)
        DB-->>-RS: ok
    end
    RS->>+SS: checkSubscriptions(rate)
    SS-->>-RS: перевірено, як у S1
    RS-->>-SC: оновлено
```
