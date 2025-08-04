# 🚀 Развёртывание Recommendation Service

## 1 Требуемые сервисы
Для работы приложения необходимы:
- **Java 17** (JDK)
- **PostgreSQL** (для динамических правил)
- **H2 Database** (используется в режиме read-only для транзакционной БД)
- (опционально) **Nginx** или другой reverse-proxy для публикации в проде

---

## 2 Сборка проекта
Если используешь Maven Wrapper:
./mvnw clean package

Если Maven установлен глобально:
mvn clean package

После сборки будет создан JAR-файл:
target/recommendation-service.jar

---

## 3 Запуск проекта

### Обычный запуск
java -jar target/recommendation-service.jar

### С указанием профиля
SPRING_PROFILES_ACTIVE=default java -jar target/recommendation-service.jar

### Пример с переменными окружения
SPRING_DYNAMIC_DATASOURCE_URL=jdbc:postgresql://localhost:5432/rulesdb \
SPRING_DYNAMIC_DATASOURCE_USERNAME=postgres \
SPRING_DYNAMIC_DATASOURCE_PASSWORD=secret \
TELEGRAM_BOT_USERNAME=MyBot \
TELEGRAM_BOT_TOKEN=123456:abcdef \
java -jar target/recommendation-service.jar

---

## 4 Переменные окружения

- **SPRING_DYNAMIC_DATASOURCE_URL** – URL подключения к PostgreSQL (например: `jdbc:postgresql://localhost:5432/rulesdb`)
- **SPRING_DYNAMIC_DATASOURCE_USERNAME** – логин для PostgreSQL
- **SPRING_DYNAMIC_DATASOURCE_PASSWORD** – пароль для PostgreSQL
- **SPRING_PROFILES_ACTIVE** – активный профиль (`default`, `prod`)
- **TELEGRAM_BOT_USERNAME** – имя Telegram-бота
- **TELEGRAM_BOT_TOKEN** – токен Telegram-бота

---

## 5 Endpoints после запуска

- Swagger UI: http://localhost:8080/swagger-ui.html
- OpenAPI JSON: http://localhost:8080/v3/api-docs
- REST API: GET /recommendation/{userId}

---

## 6 Подключение к H2 Console (для отладки)

- URL: http://localhost:8080/h2-console
- JDBC URL: jdbc:h2:file:./transaction
- Username: sa
- Password: *(пусто)*

---

## 7 Рекомендации для продакшн

- Использовать Nginx как reverse-proxy и SSL-терминацию
- Задать SPRING_PROFILES_ACTIVE=prod
- Настроить логирование (logback) и мониторинг (например, Prometheus + Grafana)
- Ограничить доступ к H2 Console в продакшн-среде (отключить или зафайрволлить)
