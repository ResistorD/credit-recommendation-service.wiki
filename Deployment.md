# Развертывание

## Требования

- Java 17
- Maven
- H2 Database (встроенная)
- Переменные окружения для Spring Boot:
    - `APPLICATION_NAME` — имя приложения
    - `SERVER_PORT` — порт сервера
    - `SPRING_DATASOURCE_URL` — URL базы данных H2
    - `SPRING_DATASOURCE_USERNAME` — имя пользователя базы
    - `SPRING_DATASOURCE_PASSWORD` — пароль базы (если есть)

## Сборка

```bash
mvn clean package
```

## Запуск

```bash
java -jar target/credit-recommendation-0.0.1-SNAPSHOT.jar
```

Приложение будет доступно по адресу `http://localhost:<SERVER_PORT>/`.

Swagger UI:
http://localhost:8080/swagger-ui

Примечание:
Встроенная база данных H2 создаётся автоматически при первом запуске.
