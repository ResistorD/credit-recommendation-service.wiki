# REST API

Сервис предоставляет следующие основные эндпоинты:

- **GET /recommendation/{user_id}** — получить рекомендации для пользователя.
- **GET /info** — информация о сервисе.
- **POST /rules** — добавить или изменить динамическое правило.
- **GET /rule-stats** — получить статистику работы правил.
- **DELETE /management/clear-caches** - очистить кеши.
- **POST /rules/{id}** - удалить правило.
- **GET /management/info** - информация о состоянии приложения.

Документация API формата OpenAPI (Swagger) создается отдельно для удобства интеграторов и разработчиков.

Пример ответа GET /recommendation/<user_id>:
```json
{
  "user_id": "<user_id>",
  "recommendations": [
    {
      "id": "<product_id>",
      "name": "<product_name>",
      "text": "<product_description>"
    }
  ]
}
```

Если для пользователя нет подходящих рекомендаций, массив `recommendations` возвращается пустым.
