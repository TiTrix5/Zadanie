Учебное Java-приложение (Spring Boot) для мониторинга доступности сервисов.

Сервис по расписанию опрашивает заданные health endpoints, сохраняет результаты проверок в PostgreSQL и предоставляет REST API (JSON) для анализа доступности сервисов.

Проект позволяет получать:
- периоды недоступности за выбранный интервал времени
- процент доступности (availability %) за интервал
- сводку (availability + outages)
- причины недоступности (timeout / DNS / SSL / HTTP 4xx / 5xx / invalid JSON и т.д.)

---

Требования, которые закрывает проект

Авторизация пользователей (Spring Security, HTTP Basic Auth, пользователи в БД)  
Admin API для управления мониторимыми сервисами  
Cron-сбор метрик доступности (по расписанию, по умолчанию раз в минуту)  
REST API (JSON) для получения метрик доступности  
Обработка и хранение различных причин недоступности  
PostgreSQL + Flyway (миграции БД)  
Swagger UI (OpenAPI)  

---

Формат health endpoint

Каждый мониторимый сервис должен иметь HTTP endpoint, возвращающий JSON в формате, совместимом с Spring Boot Actuator.

Ожидается верхнеуровневое поле `status`:

{"status":"UP"}

или

{"status":"DOWN"}

Если запрос завершился ошибкой (timeout / DNS / SSL / HTTP 4xx / 5xx / невалидный JSON / отсутствует поле status), проверка считается `DOWN`, а причина ошибки сохраняется в базе данных.

---

Стек технологий

- Java 17 (проект компилируется как release 17)
- Spring Boot 3.3.x
- Spring Web
- Spring Security
- Spring Data JPA
- Maven
- PostgreSQL
- Flyway migrations
- Swagger UI (OpenAPI)

---

Что должно быть установлено

JDK 17+
java -version

Maven 3.9+
mvn -v

PostgreSQL 12+
psql --version

---

Запуск (без Docker)

1) Создание базы данных

Создай базу данных (пример через psql):

psql -U postgres -c "CREATE DATABASE service_monitor;"

Если `psql` не найден в системе, запускай его напрямую из:
C:\Program Files\PostgreSQL\<version>\bin\psql.exe

---

2) Настройка подключения к БД

Открой файл:

src/main/resources/application.yml

Проверь или измени настройки подключения:

spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/service_monitor
    username: postgres
    password: postgres

Пароль должен совпадать с реальным паролем пользователя PostgreSQL.

---

3) Запуск приложения

Запускать из корня проекта (где находится `pom.xml`):

mvn clean spring-boot:run

После успешного старта в логах появится строка вида:

Started ServiceMonitorApplication ...

Приложение будет работать, пока открыт терминал.

---

Важно для PostgreSQL 16+ (Flyway)

Если при запуске появляется ошибка:

Unsupported Database: PostgreSQL ...

Добавь зависимость в `pom.xml` рядом с `flyway-core`:

<dependency>
  <groupId>org.flywaydb</groupId>
  <artifactId>flyway-database-postgresql</artifactId>
</dependency>

После этого перезапусти приложение:

mvn -U clean spring-boot:run

---

Swagger UI

После запуска приложения:

Swagger UI:
http://localhost:8080/swagger-ui/index.html

OpenAPI JSON:
http://localhost:8080/v3/api-docs

---

Авторизация (Basic Auth)

Используется HTTP Basic Authentication.

Тестовые пользователи создаются Flyway-миграцией (V1__init.sql).

ADMIN:
login: admin
password: admin123

USER:
login: user
password: user123

---

API

Admin API (только роль ADMIN)

Базовый путь:
/api/admin/apps

GET   /api/admin/apps            — список приложений  
GET   /api/admin/apps/{id}       — получить приложение по id  
POST  /api/admin/apps            — добавить приложение  
PUT   /api/admin/apps/{id}       — обновить приложение  
PATCH /api/admin/apps/{id}/active — включить / выключить мониторинг  

Пример добавления приложения (PowerShell)

В PowerShell рекомендуется использовать `curl.exe`, а не алиас `curl`:

curl.exe -u admin:admin123 -X POST "http://localhost:8080/api/admin/apps" ^
  -H "Content-Type: application/json" ^
  -d "{"name":"demo","healthUrl":"http://localhost:8081/actuator/health","active":true}"

---

Metrics API (USER или ADMIN)

GET /api/metrics/apps/{id}/availability?from=...&to=...
GET /api/metrics/apps/{id}/outages?from=...&to=...
GET /api/metrics/apps/{id}/summary?from=...&to=...

Параметры запроса:

from и to — время в формате ISO-8601  
Пример: 2025-01-01T00:00:00Z

Пример запроса availability:

curl.exe -u user:user123 "http://localhost:8080/api/metrics/apps/1/availability?from=2025-01-01T00:00:00Z&to=2025-12-31T23:59:59Z"

---

Как работает сбор метрик (cron)

Расписание задаётся в `application.yml`:

app:
  monitoring:
    cron: "0 * * * * *"

Используется Spring cron (6 полей, с секундами).

По умолчанию:
каждую минуту в 0 секунд.

Для ускорения (например, раз в 10 секунд):

app:
  monitoring:
    cron: "*/10 * * * * *"

---

База данных (кратко)

Таблицы создаются Flyway-миграциями:

users — пользователи (логин, хэш пароля, роль)  
monitored_app — мониторимые приложения (name, health_url, active)  
health_check — результаты проверок (timestamp, status, error_type, http_status, latency и т.д.)

Миграции находятся в:
src/main/resources/db/migration/

---

Частые проблемы

mvn не распознан  
Установи Maven и добавь путь к `bin` в PATH, затем открой новый терминал.

Ошибка подключения к PostgreSQL (28P01 / password authentication failed)  
Проверь username/password в application.yml и что PostgreSQL запущен.

Порт 8080 занят  
Измени порт в application.yml:

server:
  port: 8081