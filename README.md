# Проект-шаблон: Веб-визитка + Android CRM («НАШЕ АГЕНТСТВО»)

Готовый комплект для развёртывания экосистемы риэлтора на **Android** под единым корпоративным доменом `.ru`.

## Состав проекта
* `web-card/` — автономная веб-визитка / Telegram Mini App (Black & Gold) + `worker/lead-proxy-worker.js` (защищённый Cloudflare Worker прокси).
* `android-crm/` — нативное Android CRM-приложение (Kotlin + Jetpack Compose + Material 3, 4 вкладки: Клиенты, Скрипты, Ипотека 2026, Визитка).
* `ПРОМПТ_ANDROID.md` — мастер-промпт для запуска нового риэлтора команды за 1 чат.

## Архитектура на домене `.ru`
* Визитка риэлтора: `https://<slug>.<ваш-домен>.ru` (или `https://<ваш-домен>.ru/<slug>`)
* Прокси-воркер заявок: `https://<slug>-lead-proxy.<subdomain>.workers.dev` (или `https://api.<ваш-домен>.ru`)
* Android CRM: персональный APK (`com.nasheagentstvo.realtor.<slug>`) с автоимпортом заявок каждые 30 секунд.
