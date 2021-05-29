## Prerequisites
  - Setup docker on your local machine
  - change the default configuration of database: `config/database.yml`
```
default: &default
  adapter: postgresql
  pool: <%= ENV.fetch("RAILS_MAX_THREADS") { 5 } %>
  host: db
  port: 5432
  username: postgres
  password: password
  timeout: 5000
```
  - create a new file `.env.development`
  - Add the following env variables
```
DATABASE_HOST=db
DATABASE_USERNAME=postgres
DATABASE_PASSWORD=password
DATABASE_PORT=5432
```

- create a new file `.env.test` for rspec
- Add the following env variables
```
DATABASE_HOST=db
DATABASE_USERNAME=postgres
DATABASE_PASSWORD=password
DATABASE_PORT=5432

```
