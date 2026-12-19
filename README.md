# jpa_layered

A small layered Java project built to practise JPA and Hibernate: the DAO, service and controller
layers kept separate, one `Employee` entity, and a MySQL persistence unit.

## Layout

```
src/
  com/dao/            EmployeeDao, EmployeeDaoImpl, JPAUtil (EntityManager setup)
  demo/model/         Employee entity
  demo/service/       EmployeeService, EmployeeServiceImpl
  demo/controller/    Client (main class)
  META-INF/           Persistence.xml (persistence unit "layered", MySQL schema "test")
README.md
```

## What it does

`Client.main` creates an `Employee` and passes it to the service, which delegates to the DAO.
`EmployeeDaoImpl` uses an `EntityManager` for `persist`, `find`, `merge` and `remove`, covering add,
read, update and delete. The update and delete calls in `Client` are left commented out so you can
try them one at a time.

## Database

`src/META-INF/Persistence.xml` points at `jdbc:mysql://localhost:3306/test` with
`hibernate.hbm2ddl.auto=create`, so the table is recreated on each run. The password field is empty
in this copy; set it to the password of your own local MySQL instance before running.

## Run

Put a JPA provider (Hibernate 4), the MySQL connector and the driver on the classpath, start MySQL
with a `test` schema, then run `demo.controller.Client`.

This was a 2025 practice project, written to understand how the layers fit together.
