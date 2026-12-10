# Employee Service

REST API на Spring Boot для управления сотрудниками (CRUD).

## Технологии
Java 17, Spring Boot, Spring Web, Spring Data JPA, PostgreSQL

## Запуск
1. Создайте базу `employees_db` в PostgreSQL.
2. В application.properties проверьте порт (в проекте 5433).
3. Задайте переменную окружения DB_PASSWORD с паролем пользователя postgres.
4. Запустите EmployeeServiceApplication.

## Эндпоинты
| Метод | Адрес | Описание |
|---|---|---|
| POST | /api/employee | создать |
| GET | /api/employee | получить всех |
| GET | /api/employee/{id} | получить по id |
| PUT | /api/employee/{id} | изменить |
| DELETE | /api/employee/{id} | удалить |

Пример тела запроса:
{"name": "Asan", "position": "Java Developer", "salary": 1500.0}


## Автор
Проект создан в рамках стажировки по Java.
