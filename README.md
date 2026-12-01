## Стек
Java 21, Spring Boot 4.1, Spring Security (OAuth2 Resource Server / JWT), Spring JDBC, PostgreSQL, BCrypt, Maven.

## Необходимые переменные окружения и запуск
```shell
export JWT_SECRET="$(openssl rand -base64 48)"
export DB_PASSWORD="<password>" 
export APP_ADMIN_PASSWORD="<password_at_least_12_symbols>" 
mvn spring-boot:run
```
После приложение будет доступно по адресу `http://localhost:18081`

## API

| Метод | Путь          | Доступ          | Описание                          |
|-------|---------------|-----------------|-----------------------------------|
| POST  | `/auth/login` | публичный       | Аутентификация, выдача JWT        |
| GET   | `/api/data`   | только с JWT    | Список постов текущего пользователя |
| POST  | `/api/data`   | только с JWT    | Создание поста                    |


## Примеры вызовов 
```shell
curl -i -s http://localhost:18081/api/data
curl -s -X POST http://localhost:18081/auth/login \
  -H "Content-Type: application/json" \
  -d "{\"username\":\"admin\",\"password\":\"${APP_ADMIN_PASSWORD}\"}"

curl -s -H "Authorization: Bearer $TOKEN" http://localhost:18081/api/data

 curl -s -X POST http://localhost:18081/api/data \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"content":"post text"}'
```