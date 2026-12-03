# Мастер-промпт: Веб-визитка + Android CRM (на домене `.ru`)

Инструкция: скопируйте блок ниже в новый чат, заполните анкету риэлтора, прикрепите портретное фото и отправьте.

---

Создай под ключ защищённую экосистему для риэлтора нашей команды на **Android** (Веб-визитка / Telegram Mini App + Cloudflare Worker прокси + публикация на корпоративном домене `.ru` + Android CRM APK) в едином стиле Black & Gold.

РАБОТАЙ МАКСИМАЛЬНО АВТОНОМНО:
- Сам придумай латинский `slug`, уникальный канал автосинхронизации `ntfy.sh`, имя Cloudflare Worker (`<slug>-lead-proxy`), уникальный Android `applicationId` (`com.nasheagentstvo.realtor.<slug>`) и рабочие папки.
- Эталонные исходники бери из `E:\проэкты Антигравити\crm-card-android\web-card` и `E:\проэкты Антигравити\crm-card-android\android-crm`.
- **БЕЗОПАСНОСТЬ ОБЯЗАТЕЛЬНА:** в открытом `web-card/config.js` указывай ТОЛЬКО `leadProxyUrl`. Поля `telegramBotToken`, `telegramChatId` и `crmSyncTopic` должны быть пустыми `""`. Все секреты хранятся строго в зашифрованных **Secrets** Cloudflare Worker.

1. АНКЕТА НОВОГО РИЭЛТОРА (ЗАПОЛНИТЬ ТОЛЬКО ЭТО):
- Корпоративный домен `.ru`: [например: nashe-spb.ru]
- Имя и фамилия: [Имя Фамилия]
- Должность / география: [Эксперт по недвижимости • Все города России]
- Регион / филиал: [Филиал: Санкт-Петербург, ЛО и все города России]
- Телефон: [+7 9XX XXX XX XX]
- Email: [email@example.com]
- Telegram: [@username]
- WhatsApp ссылка: [https://wa.me/79XXXXXXXXX]
- MAX ссылка: [https://max.ru/u/...]
- Telegram-бот: [@bot_username] | Токен: [ТОКЕН_ОТ_BOTFATHER] | Chat ID риэлтора: [CHAT_ID]
- Портрет риэлтора: [прикреплено к этому сообщению]

2. АВТОМАТИЧЕСКИЙ ПАЙПЛАЙН:

ШАГ 1 — Защищённый Cloudflare Worker (`<slug>-lead-proxy`):
- Возьми `web-card/worker/lead-proxy-worker.js`, задеплой Worker в Cloudflare, добавь зашифрованные **Secrets**: `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, `NTFY_TOPIC` (+ `ALLOWED_ORIGINS` с доменом визитки).
- Проверь `GET` (`status: "ready"`) и тестовый `POST` (`telegram: true, ntfy: true`).

ШАГ 2 — Веб-визитка / Telegram Mini App:
- Обрежь фото в портрет + создай обложку `640x360 px` для `@BotFather`.
- В `config.js` пропиши контакты риэлтора и `leadProxyUrl`, оставив открытые поля секретов пустыми `""`.
- Опубликуй на GitHub Pages / Cloudflare Pages и привяжи красивую ссылку `https://<slug>.<домен>.ru` (или `https://<домен>.ru/<slug>`).

ШАГ 3 — Android CRM APK (`com.nasheagentstvo.realtor.<slug>`):
- Пропиши контакты, красивые ссылки на визитку, новый `DEFAULT_CLOUD_TOPIC` в `TelegramLeadSync.kt`, новый `telegramBotToken` в `RealtorModels.kt` и `RealtorStorage.kt`.
- Собери `assembleDebug`, установи поверх по ADB (`adb install -r`, если подключён телефон), запусти и проверь 0 крашей.

ШАГ 4 — Итоговый отчёт:
- Выдай красивую ссылку визитки на `.ru`, прямую ссылку `https://t.me/<bot>/card`, URL Cloudflare Worker, путь к APK и инструкцию для `@BotFather` (`/newapp`) с обложкой `640x360`.
