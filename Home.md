# Recommendation Service

Recommendation Service — это Spring Boot приложение для персонализированных рекомендаций банковских продуктов.

Сервис принимает ID пользователя и возвращает список подходящих продуктов с описанием и уникальным ID. Решение использует базу данных H2 (read-only) и SQL-запросы через JdbcTemplate для вычисления правил.

## Основные особенности
- Три набора правил: **Invest500**, **TopSaving**, **SimpleCredit**.
- Работа только на чтение с предоставленной базой данных.
- Чёткий REST API: `GET /recommendation/{user_id}`.
- Конфигурации (ID и описания продуктов) вынесены в `application.yml`.

[Перейти к требованиям →](https://github.com/WalterMitty23/recommendation-service/wiki/Requirements-(%D0%A2%D1%80%D0%B5%D0%B1%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F))