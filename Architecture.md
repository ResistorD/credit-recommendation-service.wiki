# Архитектура и компоненты

Сервис построен на Spring Boot и использует JdbcTemplate для работы с базой данных H2. Основные компоненты:

- **RecommendationService** — основной сервис для вычисления и выдачи рекомендаций пользователю.
- **RecommendationRuleSet** — интерфейс для реализации наборов правил для продукта.
- **DebtInvestSavingsRule** — пример конкретного набора правил, который проверяет транзакции пользователя.
- **Repositories** — слой доступа к данным (транзакции, продукты, статистика правил).
- **Controllers** — обработка REST-запросов и управление правилами.
- **Telegram Bot** — интеграция с пользователями через чат.

### Диаграмма компонентов (Component Diagram)
```
[Client / Telegram] ---> [Controllers] ---> [RecommendationService] ---> [Repositories] ---> [H2 Database]
[Management API] ---> [RuleController] ---> [RuleService] ---> [RuleStatsRepository]
```

### Диаграмма активности (Activity Diagram) - выдача рекомендаций
```
Start -> Получить user_id -> Для каждого продукта: Проверить правила ->
[Подходит?] -> Да: добавить в recommendations -> Нет: пропустить -> End
```