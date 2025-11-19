API предоставляет доступ к функционалу управления сущностями системы.

**Работа с проектами :**

`GET /api/projects` — Поиск проектов по фильтру (все поля фильтра опциональны).

_Тело запроса:_

**`{`**\
**`"id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",`**\
**`"title": "string",`**\
**`"description": "string",`**\
**`"status": "CREATED",`**\
**`"createdBy": "3fa85f64-5717-4562-b3fc-2c963f66afa6",`**\
**`"updatedBy": "3fa85f64-5717-4562-b3fc-2c963f66afa6",`**\
**`"createdAtFrom": "2025-07-01T18:27:35.600Z",`**\
**`"createdAtTo": "2025-07-01T18:27:35.600Z",`**\
**`"updatedAtFrom": "2025-07-01T18:27:35.600Z",`**\
**`"updatedAtTo": "2025-07-01T18:27:35.600Z"`**\
**`}`**

_Ответ:_

* 200 OK:

  **`[ { "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "title": "string", "description": "string", "status": "CREATED", "createdBy": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "updatedBy": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "createdAt": "2025-07-01T18:27:35.601Z", "updatedAt": "2025-07-01T18:27:35.601Z" } ]`**
* 400 Bad Request: Неверные данные.

`PUT /api/projects` — Создание/изменение проекта (если в теле есть id - изменение, если нет - создание ).

_Тело запроса:_

**`{ "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "title": "string", "description": "string", "status": "CREATED" }`**

_Ответ:_

* 200 OK:

  **`{ "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "title": "string", "description": "string", "status": "CREATED", "createdBy": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "updatedBy": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "createdAt": "2025-07-01T18:31:52.583Z", "updatedAt": "2025-07-01T18:31:52.583Z" }`**
* 400 Bad Request\_:\_ Неверные данные.
* 404 Not Found: Проект не найден.
* 409 Conflict: Неверное состояние передаваемого объекта.

`DELETE /api/projects/{projectId}` — Удаление проекта.

_Пример запроса:_

`DELETE /api/projects/3fa85f64-5717-4562-b3fc-2c963f66afa6`

_Ответ:_

* 204 No Content: Успешное удаление.
* 400 Bad Request: Неверные данные.
* 404 Not Found: Проект не найден.
* 409 Conflict: Неверное состояние передаваемого объекта.

**Работа со столбцами:**

`GET /api/columns` — Поиск столбцов по фильтру (все поля фильтра опциональны).

_Тело запроса:_

**`{ "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "projectId": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "title": "string", "description": "string", "isDefault": true, "createdBy": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "updatedBy": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "createdAtFrom": "2025-07-01T18:55:11.201Z", "createdAtTo": "2025-07-01T18:55:11.201Z", "updatedAtFrom": "2025-07-01T18:55:11.201Z", "updatedAtTo": "2025-07-01T18:55:11.201Z" }`**

_Ответ:_

* 200 OK:

  **`[ { "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "projectId": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "title": "string", "description": "string", "createdBy": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "updatedBy": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "createdAt": "2025-07-01T18:55:11.201Z", "updatedAt": "2025-07-01T18:55:11.201Z", "default": true } ]`**
* 400 Bad Request: Неверные данные.

`PUT /api/projects/{projectId}/columns` — Создание/изменение столбца (если в теле есть id - изменение, если нет - создание ).

_Тело запроса:_

**`{ "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "projectId": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "title": "string", "description": "string", "default": true }`**

_Ответ:_

* 200 OK:

  **`{ "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "projectId": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "title": "string", "description": "string", "createdBy": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "updatedBy": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "createdAt": "2025-07-01T18:56:19.316Z", "updatedAt": "2025-07-01T18:56:19.316Z", "default": true }`**
* 400 Bad Request: Неверные данные.
* 404 Not Found: Проект или столбец не найден.

`DELETE /api/columns/{columnId}` — Удаление проекта.

_Пример запроса:_

`DELETE /api/columns/3fa85f64-5717-4562-b3fc-2c963f66afa6`

_Ответ:_

* 204 No Content: Успешное удаление.
* 400 Bad Request: Неверные данные.
* 404 Not Found: Столбец не найден.
* 409 Conflict: Неверное состояние передаваемого объекта.

**Работа с задачами:**

`GET /api/tasks` — Поиск задач по фильтру (все поля фильтра опциональны).

_Тело запроса:_

**`{ "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "columnId": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "title": "string", "description": "string", "plannedDueDateFrom": "2025-07-01", "plannedDueDateTo": "2025-07-01", "status": "CREATED", "createdBy": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "updatedBy": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "createdAtFrom": "2025-07-01T19:02:03.781Z", "createdAtTo": "2025-07-01T19:02:03.781Z", "updatedAtFrom": "2025-07-01T19:02:03.781Z", "updatedAtTo": "2025-07-01T19:02:03.781Z" }`**

_Ответ:_

* 200 OK:

  **`[ { "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "columnId": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "title": "string", "description": "string", "plannedDueDate": "2025-07-01", "status": "CREATED", "createdBy": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "updatedBy": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "createdAt": "2025-07-01T19:02:03.782Z", "updatedAt": "2025-07-01T19:02:03.782Z", "parameters": { "additionalProp1": "string", "additionalProp2": "string", "additionalProp3": "string" } } ]`**
* 400 Bad Request: Неверные данные.

`PUT /api/projects/{projectId}/tasks` — Создание/изменение задачи (если в теле есть id - изменение, если нет - создание ).

_Тело запроса:_

**`{ "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "columnId": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "title": "string", "description": "string", "plannedDueDate": "2025-07-01", "status": "CREATED", "parameters": { "additionalProp1": "string", "additionalProp2": "string", "additionalProp3": "string" } }`**

_Ответ:_

* 200 OK:

  **`{ "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "columnId": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "title": "string", "description": "string", "plannedDueDate": "2025-07-01", "status": "CREATED", "createdBy": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "updatedBy": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "createdAt": "2025-07-01T19:03:44.061Z", "updatedAt": "2025-07-01T19:03:44.061Z", "parameters": { "additionalProp1": "string", "additionalProp2": "string", "additionalProp3": "string" } }`**
* 400 Bad Request: Неверные данные.
* 404 Not Found: Проект, столбец или задача не найдена.
* 409 Conflict: Неверное состояние передаваемого объекта.

`GET /api/usersTasks` — Поиск отношений пользователь-задача по фильтру (все поля фильтра опциональны).

_Тело запроса:_

**`{ "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "userId": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "taskId": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "timeConsumedFrom": 1073741824, "timeConsumedTo": 1073741824, "isAssigned": true }`**

_Ответ:_

* 200 OK:

  **`[ { "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "userId": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "taskId": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "timeConsumed": 1073741824, "isAssigned": true } ]`**
* 400 Bad Request: Неверные данные.

`PUT /api/tasks/{taskId}/users/{userId}` — Создание/изменение связи пользователь-задача (если в теле есть id - изменение, если нет - создание ).

_Тело запроса:_

**`{ "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "userId": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "taskId": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "timeConsumed": 1073741824, "isAssigned": true }`**

_Ответ:_

* 200 OK:

  **`{ "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "userId": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "taskId": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "timeConsumed": 1073741824, "isAssigned": true }`**
* 400 Bad Request: Неверные данные.
* 404 Not Found: задача или пользователь не найден.
* 409 Conflict: Неверное состояние передаваемого объекта.

**Работа с пользователями:**

`GET /api/users` — Поиск пользователей по фильтру (все поля фильтра опциональны).

_Тело запроса:_

**`{ "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "fname": "string", "sname": "string", "lname": "string", "email": "string", "role": "CLIENT", "birthDateFrom": "2025-07-01", "birthDateTo": "2025-07-01", "position": "string", "status": "CREATED", "createdBy": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "updatedBy": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "createdAtFrom": "2025-07-01T19:11:20.566Z", "createdAtTo": "2025-07-01T19:11:20.566Z", "updatedAtFrom": "2025-07-01T19:11:20.566Z", "updatedAtTo": "2025-07-01T19:11:20.566Z" }`**

_Ответ:_

* 200 OK:

  **`[ { "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "fname": "string", "sname": "string", "lname": "string", "email": "string", "password": "stringst", "role": "CLIENT", "status": "CREATED", "birthDate": "2025-07-01", "position": "string", "createdBy": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "updatedBy": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "createdAt": "2025-07-01T19:11:20.579Z", "updatedAt": "2025-07-01T19:11:20.579Z" } ]`**
* 400 Bad Request: Неверные данные.

`PUT /api/users` — Создание/изменение пользователя (если в теле есть id - изменение, если нет - создание ).

_Тело запроса:_

**`{ "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "fname": "string", "sname": "string", "lname": "string", "email": "string", "password": "stringst", "role": "CLIENT", "status": "CREATED", "birthDate": "2025-07-01", "position": "string" }`**

_Ответ:_

* 200 OK:

  **`{ "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "fname": "string", "sname": "string", "lname": "string", "email": "string", "password": "stringst", "role": "CLIENT", "status": "CREATED", "birthDate": "2025-07-01", "position": "string", "createdBy": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "updatedBy": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "createdAt": "2025-07-01T19:11:51.649Z", "updatedAt": "2025-07-01T19:11:51.649Z" }`**
* 400 Bad Request: Неверные данные.
* 404 Not Found: Пользователь не найден.

`PUT /api/users/{userId}/password` — Изменение пароля пользователя.

_Пример запроса:_

`PUT /api/users/04a484e3-5708-489d-b5aa-0ed3abb6edee/password?oldPassword=pass1344&newPassword=pass13442`

_Ответ:_

* 200 OK:

  **`{ "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "fname": "string", "sname": "string", "lname": "string", "email": "string", "password": "stringst", "role": "CLIENT", "status": "CREATED", "birthDate": "2025-07-01", "position": "string", "createdBy": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "updatedBy": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "createdAt": "2025-07-01T19:15:05.446Z", "updatedAt": "2025-07-01T19:15:05.446Z" }`**
* 400 Bad Request: Неверные данные.
* 404 Not Found: Пользователь не найден.
* 409 Conflict: Неверное состояние передаваемого объекта.

`DELETE /api/users/{userId}` — Удаление пользователя.

_Пример запроса:_

`DELETE /api/users/3fa85f64-5717-4562-b3fc-2c963f66afa6`

_Ответ:_

* 204 No Content: Успешное удаление.
* 400 Bad Request: Неверные данные.
* 404 Not Found: Пользователь не найден.
* 409 Conflict: Неверное состояние передаваемого объекта.

**Работа с тегами:**

`GET /api/tags` — Поиск тегов по фильтру (все поля фильтра опциональны).

_Тело запроса:_

**`{ "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "name": "string", "createdBy": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "updatedBy": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "createdAtFrom": "2025-07-01T19:22:19.427Z", "createdAtTo": "2025-07-01T19:22:19.427Z", "updatedAtFrom": "2025-07-01T19:22:19.427Z", "updatedAtTo": "2025-07-01T19:22:19.427Z" }`**

_Ответ:_

* 200 OK:

  **`[ { "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "name": "string", "createdBy": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "updatedBy": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "createdAt": "2025-07-01T19:22:19.428Z", "updatedAt": "2025-07-01T19:22:19.428Z" } ]`**
* 400 Bad Request: Неверные данные.

`PUT /api/tags` — Создание/изменение тега (если в теле есть id - изменение, если нет - создание ).

_Тело запроса:_

**`{ "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "name": "string" }`**

_Ответ:_

* 200 OK:

  **`{ "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "name": "string", "createdBy": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "updatedBy": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "createdAt": "2025-07-01T19:22:49.489Z", "updatedAt": "2025-07-01T19:22:49.489Z" }`**
* 400 Bad Request: Неверные данные.
* 404 Not Found: Тег не найден.
* 409 Conflict: Неверное состояние передаваемого объекта.

`DELETE /api/tags/{tagId}` — Удаление тега.

_Пример запроса:_

`DELETE /api/tags/3fa85f64-5717-4562-b3fc-2c963f66afa6`

_Ответ:_

* 204 No Content: Успешное удаление.
* 400 Bad Request: Неверные данные.
* 404 Not Found: Тег не найден.
* 409 Conflict: Неверное состояние передаваемого объекта.

`GET /api/tasksTags` — Поиск отношений задача-тег по фильтру (все поля фильтра опциональны).

_Тело запроса:_

**`{ "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "taskId": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "tagId": "3fa85f64-5717-4562-b3fc-2c963f66afa6" }`**

_Ответ:_

* 200 OK:

  **`[ { "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "taskId": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "tagId": "3fa85f64-5717-4562-b3fc-2c963f66afa6" } ]`**
* 400 Bad Request: Неверные данные.

`PUT /api/tasks/{taskId}/tags/{tagId}` — Создание/изменение связи задача-тег (если в теле есть id - изменение, если нет - создание ).

_Пример запроса:_

`PUT /api/tasks/3fa85f64-5717-4562-b3fc-2c963f66afa6/tags/3fa85f64-5717-4562-b3fc-2c963f66afa6`

_Ответ:_

* 200 OK:

  **`{ "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "taskId": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "tagId": "3fa85f64-5717-4562-b3fc-2c963f66afa6" }`**
* 400 Bad Request: Неверные данные.
* 404 Not Found: Связь не найдена.
* 409 Conflict: Неверное состояние передаваемого объекта.

`DELETE /api/tasksTags/{taskTagId}` — Удаление связи задача-тег.

_Пример запроса:_

`DELETE /api/tasksTags/3fa85f64-5717-4562-b3fc-2c963f66afa6`

_Ответ:_

* 204 No Content: Успешное удаление.
* 400 Bad Request: Неверные данные.
* 404 Not Found: Связь не найдена.
* 409 Conflict: Неверное состояние передаваемого объекта.

**Работа с документами:**

`GET /api/documents` — Поиск записи со сведениями о файле по фильтру (все поля фильтра опциональны).

_Тело запроса:_

**`{ "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "taskId": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "fileName": "string", "fileType": "string", "fileSizeFrom": 1073741824, "fileSizeTo": 1073741824, "filePath": "string", "createdBy": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "updatedBy": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "createdAtFrom": "2025-07-01T19:31:05.322Z", "createdAtTo": "2025-07-01T19:31:05.322Z", "updatedAtFrom": "2025-07-01T19:31:05.322Z", "updatedAtTo": "2025-07-01T19:31:05.322Z" }`**

_Ответ:_

* 200 OK:

  **`[ { "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "taskId": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "fileName": "string", "fileType": "string", "fileSize": 9007199254740991, "filePath": "string", "createdBy": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "updatedBy": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "createdAt": "2025-07-01T19:31:05.323Z", "updatedAt": "2025-07-01T19:31:05.323Z" } ]`**
* 400 Bad Request: Неверные данные.

`GET /api/documents/{documentId}` — Скачать файл.

_Пример запроса:_

`GET /api/documents/3fa85f64-5717-4562-b3fc-2c963f66afa6`

_Ответ:_

* 200 OK: File
* 400 Bad Request: Неверные данные.
* 404 Not Found: Документ не найден.

`PUT /api/tasks/{taskId}/documents` — Загрузка на сервер/изменение записи файла (если в теле есть id - изменение, если нет - создание ).

_Тело запроса:_

`document = File`

_Ответ:_

* 200 OK:

  **`{ "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "taskId": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "fileName": "string", "fileType": "string", "fileSize": 9007199254740991, "filePath": "string", "createdBy": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "updatedBy": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "createdAt": "2025-07-01T19:33:22.216Z", "updatedAt": "2025-07-01T19:33:22.216Z" }`**
* 400 Bad Request: Неверные данные.
* 404 Not Found: Документ не найден.

`DELETE /api/documents/{documentId}` — Удаление файла.

_Пример запроса:_

`DELETE /api/documents/3fa85f64-5717-4562-b3fc-2c963f66afa6`

_Ответ:_

* 204 No Content: Успешное удаление.
* 400 Bad Request: Неверные данные.
* 404 Not Found: Файл не найден.

**Аутентификация пользователей:**

`POST /api/auth/sing-up` — Регистрация пользователя.

_Тело запроса:_

**`{`**\
**`  "email": "string",`**\
**`  "password": "string",`**\
**`  "fname": "string",`**\
**`  "sname": "string",`**\
**`  "lname": "string",`**\
**`  "position": "string"`**\
**`}`**\

_Ответ:_

* 200 OK:
**`{`**\
**`  "token": "string"`**\
**`}`**\

* 400 Bad Request: Неверные данные.

`POST /api/auth/sing-in` — Авторизация пользователя.

_Тело запроса:_

**`{`**\
**`  "email": "string",`**\
**`  "password": "string"`**\
**`}`**\

_Ответ:_

* 200 OK:
**`{`**\
**`  "token": "string"`**\
**`}`**\

* 401 Unauthorized: Неверные данные для входа.
