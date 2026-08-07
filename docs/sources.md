# Официальные источники

Последняя проверка: **7 августа 2026 года**.

В документации использованы первичные источники поставщиков. Блоги сравнения и рекламные обзоры третьих лиц не использовались.

## Lemonfox

- [Speech-to-Text API](https://www.lemonfox.ai/apis/speech-to-text) — endpoint, параметры, языки, форматы ответа, ограничения загрузки, diarization, word timestamps, callback, перевод и EU endpoint.
- [Главная страница и тариф](https://www.lemonfox.ai/) — $5 в месяц, 30 часов в пакете, $0.50 за дополнительные 3 часа, заявление об удалении данных после обработки и Whisper large-v3.

## Google Gemini

- [Audio understanding — Interactions API](https://ai.google.dev/gemini-api/docs/audio) — актуальный способ передачи аудио, расшифровка, diarization по инструкции, inline-лимит, форматы и технические ограничения.
- [Gemini Interactions API reference](https://ai.google.dev/api/interactions-api) — структура запроса, аудиовход и `response_format`.
- [Files API](https://ai.google.dev/gemini-api/docs/files) — загрузка, удаление, 2 ГБ на файл, 20 ГБ на проект и хранение 48 часов.
- [Модели Gemini](https://ai.google.dev/gemini-api/docs/models) — актуальные стабильные и preview-модели.
- [Gemini 3.5 Flash-Lite](https://ai.google.dev/gemini-api/docs/models/gemini-3.5-flash-lite) — поддержка аудиовхода и статус модели.
- [Цены Gemini API](https://ai.google.dev/gemini-api/docs/pricing) — цены входных и выходных токенов, Standard/Batch/Flex/Priority и использование данных по уровням.
- [Billing](https://ai.google.dev/gemini-api/docs/billing) — бесплатный и платный уровни, подключение оплаты и обращение с данными платного уровня.
- [Rate limits](https://ai.google.dev/gemini-api/docs/rate-limits) — RPM, TPM, RPD, проектные лимиты и `429 RESOURCE_EXHAUSTED`.
- [Structured outputs](https://ai.google.dev/gemini-api/docs/structured-output) — JSON-схемы, ограничения и требование проверять смысл значений.
- [Дополнительные условия Gemini API](https://ai.google.dev/gemini-api/terms) — использование данных бесплатных и платных сервисов.

## Что может измениться

Без изменения вашего кода поставщик может обновить:

- цену и состав подписки;
- доступную модель и её алиас;
- квоты конкретного проекта;
- максимальный размер или длительность;
- правила хранения и использования данных;
- список регионов;
- формат дополнительных полей ответа.

Перед закупкой или релизом откройте ссылки выше и повторно проверьте эти пункты. В приложении фиксируйте реальное имя модели и версию своей инструкции, а не только слово `gemini`.
