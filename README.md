# Student management API

REST API for creating, reading and updating students, built with Spring Boot and Spring Data JPA on an in-memory H2 database. Solution to a StackRoute assignment; the task is in [PROBLEM.md](PROBLEM.md).

## Stack

Java 11, Spring Boot 2.6, Spring Web, Spring Data JPA, H2, Maven.

## Endpoints

Port `9000`.

| Method | Path | Description |
| ------ | ---- | ----------- |
| GET | `/api/students` | List all students |
| GET | `/api/students/{id}` | Get one student |
| GET | `/api/students/grade/{grade}` | List students in a grade |
| POST | `/api/students` | Create a student |
| PUT | `/api/students` | Update a student |

Duplicates and unknown ids raise `StudentAlreadyExistsException` and `StudentNotFoundException`, mapped to HTTP errors in `ApiExceptionHandler`.

## Run

```sh
mvn spring-boot:run
mvn test
```
