# Бэкенд Secure Student Portal: шпаргалка к защите

Стек: Java 21, Spring Boot 3.3, Spring Security, H2 (база в памяти), JWT (HS256).
Запуск: `.\mvnw.cmd spring-boot:run`, сайт на http://localhost:8080 (слушает только 127.0.0.1).

## 1. Как проходит запрос

Пример: `GET /api/students/5/grades` с заголовком `Authorization: Bearer <JWT>`.

```
Браузер / Burp
   |  Authorization: Bearer <JWT>
   v
Spring Security (SecurityConfig)
   |- проверяет подпись и срок токена          -> плохой токен: 401
   |- проверяет роль по URL (/api/admin/**)     -> не та роль: 403 + запись в аудит
   v
Контроллер (GradeController)
   |- CurrentUserService: кто я (username из токена -> пользователь из БД)
   |- проверка владельца: мой ли это id?        -> нет: 403 + запись в аудит
   v
Repository -> H2 -> DTO -> JSON
```

Главное: кто ты, сервер узнаёт из подписанного токена, а не из id в URL.
id в URL означает, что ты просишь. Токен означает, кто ты. Сервер их сравнивает.

## 2. Пакеты

```
kz.narxoz.portal
|- config/   SecurityConfig, DataSeeder, AuditingAccessDeniedHandler
|- domain/   User, Course, Grade, AuditLog, Role   (таблицы БД)
|- repo/     UserRepository, GradeRepository ...   (запросы к БД)
|- service/  TokenService, CurrentUserService, AuditService, LoginAttemptService
|- web/      контроллеры (API) и dto/ (что отдаём наружу)
```

## 3. Файлы по очереди

### config/SecurityConfig.java (главный файл безопасности)
- `csrf.disable()` и `STATELESS`: сессий и cookie нет, токен идёт в заголовке. CSRF работает через cookie, поэтому здесь он не нужен.
- `headers(...)`: CSP, X-Frame-Options DENY, Referrer-Policy, Permissions-Policy (фикс T6).
- `authorizeHttpRequests`:
  - статика (`/`, `/css/**`, `/js/**`), `POST /api/auth/login` и `GET /api/info` открыты;
  - `/api/admin/**` только ADMIN (фикс T2);
  - `/api/teacher/**` для TEACHER и ADMIN;
  - `anyRequest().authenticated()`: всё остальное только с токеном (закрыто по умолчанию).
- `oauth2ResourceServer.jwt`: Spring сам проверяет подпись HS256 и срок каждого токена.
- `jwtAuthenticationConverter`: claim `roles: "STUDENT"` превращается в `ROLE_STUDENT`, по нему работает `hasRole`.
- `BCryptPasswordEncoder`: пароли в БД только как bcrypt-хэш.

### service/TokenService.java (выдача токена)
После логина создаётся JWT: `sub` = username, `uid` = id, `roles` = роль, `exp` = через 60 минут, `iss` = secure-student-portal.
Подпись делается ключом `app.jwt.secret`. Если в Burp поменять в токене `sub` или `roles`, подпись не сойдётся и сервер вернёт 401.

### service/CurrentUserService.java ("кто я")
Берёт username из проверенного токена (`SecurityContextHolder`) и загружает пользователя из БД. Все контроллеры узнают текущего пользователя через него.

### web/AuthController.java (логин)
1. Username заблокирован: ответ 429 и заголовок `Retry-After` (T5).
2. Пароль сверяется через bcrypt. Для несуществующего юзера сверка идёт с `dummyHash`, поэтому время ответа одинаковое и по нему нельзя угадать, какие логины существуют.
3. Неверно: счётчик +1, в аудит пишется FAILED, ответ 401 с общим текстом "Invalid username or password".
4. Верно: счётчик сбрасывается, в аудит пишется SUCCESS, ответ `{token, user}` (user это DTO без пароля).

### service/LoginAttemptService.java (перебор паролей, T5)
`ConcurrentHashMap`: username -> (число ошибок, до какого времени блок). После 5 ошибок блок на 300 секунд.
Хранится в памяти. Для одного демо-сервера достаточно, в реальной системе нужны Redis или БД.

### web/GradeController.java (T1, IDOR, часть Ниеткали)
До (v1):
```java
// id из URL, никакой проверки
/*
return grades.findByStudentId(studentId).stream().map(GradeDto::from).toList();*/

```
После (v2):
```java
/*User me = current.get();                          // кто я по токену
boolean allowed = switch (me.getRole()) {
    case STUDENT -> me.getId().equals(studentId);  // только свой id
    case TEACHER -> !list.isEmpty();               // только оценки своих курсов
    case ADMIN   -> true;
};
if (!allowed) {
    audit.log(me.getUsername(), "READ_GRADES student=" + studentId, "DENIED", http);
    throw new ResponseStatusException(HttpStatus.FORBIDDEN);   // 403
}*/
```
`PUT /api/grades/{id}`: менять оценку может только преподаватель этого курса или админ.

### web/UserController.java (`/api/users/{id}`)
Своя карточка видна всегда. Админ видит всех, преподаватель видит только своих студентов, остальным 403.

### web/AdminController.java (T2, часть Дамира)
Два слоя защиты: правило `/api/admin/**` в SecurityConfig и `@PreAuthorize("hasRole('ADMIN')")` на классе. Если правило URL когда-нибудь сломают, второй слой всё равно не пустит.

### web/ProfileController.java (T4, mass assignment)
`PATCH /api/me` принимает только `fullName`, `email`, `phone` (белый список). Любое другое поле (`role`, `id`, ...) даёт 400 и запись в аудит. Поля копируются вручную по одному.

### web/dto/ (T3, утечка данных)
Сущность `User` наружу не отдаётся. Отдаются record-ы `Profile` и `Contact` без `passwordHash` и `iin`. Плюс `@JsonIgnore` на этих полях в `User` как второй слой.

### service/AuditService.java и config/AuditingAccessDeniedHandler.java
Каждый 403, неудачный логин и блокировка пишутся в таблицу `AuditLog`: кто, что, результат, IP.
`REQUIRES_NEW` означает отдельную транзакцию: запись DENIED сохраняется, даже если сам запрос откатился из-за 403.

### application.properties (T6)
- `server.address=127.0.0.1`: доступ только с этого компьютера;
- H2-консоль выключена;
- `server.error.include-stacktrace=never` и т.д.: в ответах нет стектрейсов;
- секрет JWT берётся из `JWT_SECRET`, значение по умолчанию только для демо.

### config/DataSeeder.java (тестовые данные, всё выдуманное)
| id | логин | роль |
|---|---|---|
| 1 | admin | ADMIN |
| 2 | teacher_timur | TEACHER |
| 3 | teacher_saule | TEACHER |
| 4 | student_a (Aliya) | STUDENT |
| 5 | student_b (Bolat) | STUDENT |
| 6 | student_c (Dana) | STUDENT |
| 7 | teacher_sholpan | TEACHER |

База создаётся заново при каждом запуске.

## 4. Тесты T1-T6

| Тест | Атака | До (v1) | После (v2) |
|---|---|---|---|
| T1 IDOR | student_a: `GET /api/students/5/grades` | 200, оценки Bolat | 403 |
| T2 | student: `GET /api/admin/users` | 200 | 403 |
| T3 | смотрим JSON ответа | есть passwordHash и iin | только нужные поля |
| T4 | `PATCH /api/me {"role":"ADMIN"}` | роль меняется | 400 |
| T5 | 6 неверных паролей подряд | перебор без ограничений | 429 |
| T6 | `/h2-console`, ошибки, заголовки | открыто, стектрейсы | закрыто, общие ошибки, заголовки есть |

Автоматическая проверка: `.\mvnw.cmd test` (SecurityRegressionTest, 7 тестов) и `python security-tests\attack.py`.

## 5. Сценарий в Burp (задание преподавателя)

1. Burp: Proxy, Open browser, открыть `http://localhost:8080`, войти как `student_a`.
2. Proxy, HTTP history: найти `GET /api/students/4/grades`, правой кнопкой Send to Repeater.
3. В Repeater заменить `4` на `5`, нажать Send: ответ `403 Forbidden`.
4. Вернуть `4`: ответ 200, свои оценки.
5. Для сравнения "до": `git checkout v1-vulnerable`, перезапустить, тот же запрос на 5 даёт 200 и оценки Bolat. Потом `git checkout front`.
6. Войти как admin, открыть журнал аудита: там запись `READ_GRADES student=5` с результатом DENIED.

Перед `git checkout` приложение нужно остановить.

## 6. Фронтенд, связанный с безопасностью

- Номер документа на карточке показан как `******`. Настоящий номер появляется на странице только после нажатия Show. Это защита от подглядывания в экран, а не контроль доступа.
- Страница входа: кнопки демо-аккаунтов раньше хранили пароли в HTML (`data-pass="Student#2026"`), и их было видно в исходном коде страницы. Теперь кнопка заполняет только логин, пароль вводится вручную. Пароли демо-аккаунтов есть только в README как инструкция для локального запуска.
- CSP запрещает inline-скрипты и `style=""`, DOM строится через `textContent`, поэтому внедрённый HTML не выполнится (защита от XSS).

## 7. Вопросы, которые могут задать

**Почему недостаточно спрятать кнопку?**
Запрос можно отправить напрямую через Burp, Postman или DevTools, интерфейс в этом не участвует. Проверять должен сервер.

**Почему 403, а не 404?**
403 честно говорит "нельзя". 404 скрывает, что такой студент вообще есть. Задание допускает оба ответа.

**Откуда сервер знает, что я user 4?**
Из JWT. Его подписывает сервер, без секретного ключа токен не подделать.

**Что будет, если изменить токен в Burp?**
Подпись не совпадёт, ответ 401.

**Зачем DTO?**
Чтобы наружу уходили только нужные поля. Иначе в JSON попадут хэш пароля и ИИН.

**Что такое IDOR?**
Insecure Direct Object Reference: объект запрашивается по id без проверки владельца. Это OWASP Top 10, категория A01 Broken Access Control.

**Звёздочки на номере это защита доступа?**
Нет, это защита от подглядывания. Доступ к данным контролирует сервер (T1).

**Что осталось слабым?**
- блокировки логина хранятся в памяти и сбрасываются при перезапуске;
- токен нельзя отозвать раньше чем через 60 минут;
- секрет JWT по умолчанию только для демо;
- нет HTTPS, потому что всё работает на localhost.

## 8. Полезные команды (терминал IntelliJ)

```powershell
git diff v1-vulnerable front -- src/main/java/kz/narxoz/portal/web/GradeController.java
```
```powershell
.\mvnw.cmd test
```
```powershell
python security-tests\attack.py
```
