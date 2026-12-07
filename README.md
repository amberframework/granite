# Granite

> [!CAUTION]
> **Granite is hard deprecated and no longer accepts changes.**
>
> Granite was the ORM for Amber 1.x, which is also hard deprecated. Its final release is [v0.23.4](https://github.com/amberframework/granite/releases/tag/v0.23.4). Thank you to everyone who built it with us.
>
> **Amber V2 uses [Grant](https://github.com/crimson-knight/grant)**, an Active Record pattern ORM for Crystal.
>
> - **Start with Grant:** [Grant installation guide](https://github.com/crimson-knight/grant/blob/main/docs/getting-started/installation.md)
> - **Move an Amber 1.x app to V2:** [Amber migration guide](https://github.com/amberframework/amber/blob/v2-dev/docs/migration-guide.md)
> - **Contribute:** open issues and pull requests on [Grant](https://github.com/crimson-knight/grant) (see its [contributing section](https://github.com/crimson-knight/grant#contributing))

[Amber](https://github.com/amberframework/amber) is a web framework written in
the [Crystal](https://github.com/crystal-lang/crystal) language.

This project is to provide an ORM in Crystal.

## Documentation

[Documentation](docs/readme.md)

## Contributing

Granite accepts no new pull requests. Please send your contribution to [Grant](https://github.com/crimson-knight/grant), the ORM for Amber V2.

## Running tests
Granite uses Crystal's built in test framework. The tests can be run either within a [dockerized testing environment](#docker-setup) or [locally](#local-setup). 

The test suite depends on access to a PostgreSQL, MySQL, and SQLite database to ensure the adapters work as intended.

### Docker setup

There is a self-contained testing environment provided via the `docker-compose.yml` file in this repository.
We are testing against multiple databases so you have to specify which docker-compose file you would like to use.

- You can find postgres versions at https://hub.docker.com/_/postgres/
- You can find mysql versions at https://hub.docker.com/_/mysql/

After you have docker installed do the following to run tests:
#### Environment variable setup
##### Option 1
Export `.env` with `$ source ./export.sh` or `$ source .env`.

##### Option 2
Modify the `.env` file that docker-compose loads by default. The `.env` file can either be copied to the same directory as the docker-compose.{database_type}.yml files or passed as an option to the docker-compose commands `--env-file ./foo/.env`.

#### First run
> Replace "{database_type}" with "mysql" or "pg" or "sqlite". 

```
$ docker-compose -f docker/docker-compose.{database_type}.yml build spec
$ docker-compose -f docker/docker-compose.{database_type}.yml run spec
```

#### Subsequent runs

```
$ docker-compose -f docker/docker-compose.{database_type}.yml run spec
```

#### Cleanup

If you're done testing and you'd like to shut down and clean up the docker dependences run the following:

```
$ docker-compose -f docker/docker-compose.{database_type}.yml down
```

#### Run all

To run the specs for each database adapter use `./spec/run_all_specs.sh`.    This will build and run each adapter, then cleanup after itself.

### Local setup

If you'd like to test without docker you can do so by following the instructions below:

1. Install dependencies with `$ shards install `
2. Update .env to use appropriate ENV variables, or create appropriate databases.
3. Setup databases:

#### PostgreSQL

```sql
CREATE USER granite WITH PASSWORD 'password';

CREATE DATABASE granite_db;

GRANT ALL PRIVILEGES ON DATABASE granite_db TO granite;
```

#### MySQL

```sql
CREATE USER 'granite'@'localhost' IDENTIFIED BY 'password';

CREATE DATABASE granite_db;

GRANT ALL PRIVILEGES ON granite_db.* TO 'granite'@'localhost' WITH GRANT OPTION;
```

4. Export `.env` with `$ source ./export.sh` or `$ source .env`.
5. `$ crystal spec`
