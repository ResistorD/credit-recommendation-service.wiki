# Credit Recommendation Service

## Краткое описание проекта

Проект представляет собой сервис персонализированных рекомендаций банковских продуктов для клиентов банка «Стар».  
Сервис анализирует транзакции пользователей и выдает рекомендации по продуктам банка (депозитные счета, инвестиции, кредиты и т.д.) через REST API и Telegram-бота.

**Стек технологий:** Java 17 (LTS), Spring Boot 3, JDBC / JdbcTemplate, H2 Embedded Database, Maven, JUnit, Mockito. 
**Команда:** Дубов Дмитрий, Гущин Дмитрий, Хакимов Тимур.

Проект реализует MVP системы рекомендаций, учитывая статические и динамические правила продуктов. Правила проверяются на основе данных о пользователях, их транзакциях и продуктах банка.

---

### Навигация по Wiki

- [Требования (Requirements.md)](Requirements.md)
- [Таблица трейсинга требований (Traceability.md)](Traceability.md)
- [Архитектура (Architecture.md)](Architecture.md)
- [REST API (REST_API.md)](REST_API.md)
- [Развертывание (Deployment.md)](Deployment.md)

### Репозиторий:
[github.com/ResistorD/credit-recommendation-service]
