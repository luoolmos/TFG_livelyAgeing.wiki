Before starting:
* Have installed Docker
* Have installed PSQL



Installing [TimeScale DB](https://docs.timescale.com/self-hosted/latest/install/installation-docker/)


1 Run the TimescaleDB Docker image

`docker pull timescale/timescaledb-ha:pg17`



2 Run the container

`docker run -d --name timescaledb -p 5432:5432 -e POSTGRES_PASSWORD=password timescale/timescaledb-ha:pg17`



3 Connect to a DB

`psql -d "postgres://postgres:password@localhost/postgres"`



***

docker exec -it timescaledb bash

postgres@6ce3a9a10c1e:~$ psql -h localhost -U postgres -d postgres

psql (17.4 (Ubuntu 17.4-1.pgdg22.04+2))

Type "help" for help.

postgres=# \dx


| Name               | Version | Schema      | Description                                                                                   |
|--------------------|---------|-------------|-----------------------------------------------------------------------------------------------|
| plpgsql            | 1.0     | pg_catalog  | PL/pgSQL procedural language                                                                  |
| timescaledb        | 2.18.2  | public      | Enables scalable inserts and complex queries for time-series data (Community Edition)         |
| timescaledb_toolkit| 1.19.0  | public      | Library of analytical hyperfunctions, time-series pipelining, and other SQL utilities          |
