# Тестирование /website/event/history/newvolunteers (POST)

## Описание
Получение истории новых волонтёров по slug площадки и дате.

## Базовые параметры
- `url`: парк (строка, lowercase, без пробелов)
- `date`: формат `DD.MM.YYYY`

## Позитивные кейсы

| ID | Описание | Тело запроса | Ожидаемый код | Ожидаемый результат |
|----|----------|--------------|---------------|---------------------|
| TC-001 | Валидный запрос | `{"url":"terrazauralye","date":"04.01.2025"}` | 200 | JSON с данными |
| TC-002 | Валидный запрос c несуществующим парком | `{"url":"terrazauralye_1","date":"04.01.2025"}` | 200 | Пустой JSON |
| TC-003 | Дата без данных | `{ "url": "terrazauralye", "date": "" }` | 400 | `{` <br> `  "errorCode": -1,` <br> `  "errorMessage": "parsing time \"\" as \"02.01.2006\": cannot parse \"\" as \"02\"",` <br> `  "result": {}` <br> `}` |
| TC-004 | URL без данных | `{"url":"","date":"04.01.2025"}` | 400 | `{` <br> `  "errorCode": -1, ` <br> `   "errorMessage": "Key: 'NewcomersRequest.URL' Error:Field validation for 'URL' failed on the 'required' tag",` <br> `  "result": {}` <br> `}`  |
| TC-005 | Дата без данных, URL без данных | `{"url":"","date":""}` | 400 | `{` <br> `  "errorCode": -1, ` <br> `  "errorMessage": "parsing time \"\" as \"02.01.2006\": cannot parse \"\" as \"02\"",  ` <br> `  "result": {}  `  <br> `}  ` |

## Негативные кейсы (валидация)

| ID | Описание | Тело запроса | Ожидаемый код | Комментарий |
|----|----------|--------------|---------------|-------------|
| TC-010 | Несуществующий slug | `{"url":"nonexistent","date":"10.10.2026"}` | 404 или 400 | Уточнить по документации |
| TC-011 | Неверный формат даты | `{"url":"gubaylovskyecopark","date":"2026-10-10"}` | 400 | Ошибка валидации |

## Примеры curl

```bash
curl -X POST "https://nrms.dev.5verst.ru/api/v1/website/event/history/newvolunteers" \
  -H "Content-Type: application/json" \
  -d '{"url":"gubaylovskyecopark","date":"10.10.2026"}'



