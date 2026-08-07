# Быстрый старт

Ниже два минимальных способа получить текст из файла `sample.mp3`. Начните с одного провайдера, а не подключайте оба сразу.

## Что понадобится

- аудиофайл без конфиденциальных данных для первого теста;
- API-ключ выбранного сервиса;
- для Python-примеров — Python 3.10 или новее;
- понимание, что загрузка файла отправляет его внешнему провайдеру.

Ключ храните в переменной окружения. Не вставляйте его в исходный код, README, URL или журнал ошибок.

## Вариант 1. Lemonfox за один запрос

Создайте ключ в кабинете Lemonfox и задайте его в текущем окне PowerShell:

```powershell
$env:LEMONFOX_API_KEY = "ваш-ключ"
```

Отправьте файл:

```powershell
curl.exe --fail-with-body `
  --request POST "https://api.lemonfox.ai/v1/audio/transcriptions" `
  --header "Authorization: Bearer $env:LEMONFOX_API_KEY" `
  --form "file=@sample.mp3" `
  --form "language=russian" `
  --form "response_format=verbose_json"
```

Для простой строки текста замените `verbose_json` на `json`. Чтобы запросить разделение говорящих, добавьте:

```powershell
--form "speaker_labels=true"
```

Важно: метки говорящих доступны только с `response_format=verbose_json` и рассчитаны максимум на четырёх говорящих.

### То же на Python

Установите библиотеку:

```powershell
python -m pip install requests
```

```python
import os
from pathlib import Path

import requests

audio_path = Path("sample.mp3")

with audio_path.open("rb") as audio:
    response = requests.post(
        "https://api.lemonfox.ai/v1/audio/transcriptions",
        headers={"Authorization": f"Bearer {os.environ['LEMONFOX_API_KEY']}"},
        files={"file": (audio_path.name, audio, "audio/mpeg")},
        data={
            "language": "russian",
            "response_format": "verbose_json",
            "speaker_labels": "true",
        },
        timeout=(10, 900),
    )

response.raise_for_status()
result = response.json()
print(result["text"])
```

Не убирайте таймаут и `raise_for_status()`: без них зависание или HTTP-ошибка могут выглядеть как успешная пустая расшифровка.

## Вариант 2. Gemini с заданной структурой

Gemini — мультимодальная генеративная модель. Она не только распознаёт речь, но и формирует ответ по инструкции. Поэтому запрашиваем JSON и затем проверяем его в своём приложении.

Создайте ключ в Google AI Studio и задайте его:

```powershell
$env:GEMINI_API_KEY = "ваш-ключ"
python -m pip install google-genai
```

Пример использует актуальный `Interactions API` и стабильную модель `gemini-3.6-flash`:

```python
import json

from google import genai

client = genai.Client()
uploaded = client.files.upload(file="sample.mp3")

schema = {
    "type": "object",
    "properties": {
        "language": {"type": "string"},
        "text": {"type": "string"},
        "segments": {
            "type": "array",
            "items": {
                "type": "object",
                "properties": {
                    "start": {"type": "string"},
                    "end": {"type": "string"},
                    "speaker": {"type": "string"},
                    "text": {"type": "string"},
                },
                "required": ["start", "end", "speaker", "text"],
            },
        },
    },
    "required": ["language", "text", "segments"],
}

try:
    interaction = client.interactions.create(
        model="gemini-3.6-flash",
        input=[
            {
                "type": "text",
                "text": (
                    "Точно расшифруй русскую речь. Не додумывай слова. "
                    "Раздели реплики по говорящим и укажи время как MM:SS. "
                    "Если фрагмент неразборчив, напиши [неразборчиво]."
                ),
            },
            {
                "type": "audio",
                "uri": uploaded.uri,
                "mime_type": uploaded.mime_type,
            },
        ],
        response_format=schema,
    )
    result = json.loads(interaction.output_text)
    print(result["text"])
finally:
    client.files.delete(name=uploaded.name)
```

Для дешёвого массового пилота можно отдельно проверить `gemini-3.5-flash-lite`. Не заменяйте модель только из-за цены: сначала сравните точность на своих записях.

## Первая проверка

Не делайте вывод по одному чистому файлу. Возьмите минимум три записи:

1. чистая речь одного человека;
2. разговор двух людей с перебиваниями;
3. плохая запись с шумом, именами, числами и специальными терминами.

Проверьте не только «похож ли текст», но и имена, числа, пропуски, границы реплик, время ответа и стоимость. Полный маршрут описан в [проверке качества](evaluation.md).
