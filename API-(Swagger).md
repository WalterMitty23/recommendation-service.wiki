# API (Swagger)

Данный API используется для получения персонализированных банковских рекомендаций для клиентов.  
Реализован с использованием Spring Boot и документирован с помощью Swagger (springdoc-openapi).

---

## Ссылка на Swagger UI

- **Swagger UI (локально):**  
http://localhost:8080/swagger-ui/index.html

- **OpenAPI JSON (raw):**  
http://localhost:8080/v3/api-docs

---

## Эндпоинты

### **GET** `/recommendation/{userId}`

**Назначение:**  
Возвращает список рекомендованных продуктов для пользователя.

---

### Параметры

- `userId` *(UUID, path)* — ID пользователя.

---

### Пример запроса
GET http://localhost:8080/recommendation/d4a4d619-9a0c-4fc5-b0cb-76c49409546b


---

### Пример ответа

```json
{
  "user_id": "d4a4d619-9a0c-4fc5-b0cb-76c49409546b",
  "recommendations": [
    {
      "id": "59efc529-2fff-41af-baff-90ccd7402925",
      "name": "Top Saving",
      "text": "Откройте свою собственную «Копилку» с нашим банком!"
    }
  ]
}
