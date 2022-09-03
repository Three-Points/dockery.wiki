### ℹ️ Overview
> Instalar un contenedor de la imagen `postgres`, con un volumen con nombre `db-persistance`,
usando la versión 9.6.1 de Postgres. Tras ello, eliminar el contenedor y levantar un nuevo
Postgres, pero con versión 9.6.2 usando el volumen anteriormente creado.

La entrega de este ejercicio debe ser un pdf compuesto por las capturas de:

- Instalación de ambos Postgres con log
- Salida de `docker volume inspect db-persistance`
- Logs de ambos Postgres indicando que se ha iniciado correctamente, con `docker logs <container>`

### 📚 Documentation

**PostgreSQL v9.6.1**
First, we create a file named as `docker-compose.yml`. In this file, we define a postgres images as part of a pool of services with respective volume named `db-persistence`.

> **Note.**
> To bind environment variables, its necessary to create a `.env` file.

```yml
services:
  postgres:
    image: postgres:9.6.1
    container_name: postgres
    restart: always
    ports:
      - ${PG_PORT}:${PG_PORT}
    environment:
      POSTGRES_PASSWORD: ${PG_PASSWORD}
      POSTGRES_USER: ${PG_USER}
    volumes:
      - db-persistence:/var/lib/postgresql/data
      - ./docker/init.sql:/docker-entrypoint-initdb.d/init.sql

volumes:
  db-persistence:
    name: db-persistence
```

Before to launch our file, we inspect the link between environment variables and docker compose. Exec the command `docker compose convert`:

![docker_convert_1](https://github.com/Three-Points/dockery/blob/development/project/assets/persistencia_1/docker_convert_1.png)

If the output its is satisfactory as we expect, following to exec the command `docker compose up`:

![docker_compose_up_1](https://github.com/Three-Points/dockery/blob/development/project/assets/persistencia_1/docker_compose_up_1.png)

Remember that we defined a volume so for detecting the creation, exec the command `docker volume inspect db-persistence`:

![docker_volume_inspect_1](https://github.com/Three-Points/dockery/blob/development/project/assets/persistencia_1/docker_volume_inspect_1.png)

To review our history of images downloaded, we exec the command `docker images`:
![docker_images_1](https://github.com/Three-Points/dockery/blob/development/project/assets/persistencia_1/docker_images_1.png)

Finally, we launched an initial script in SQL language so to connect our database, enter the keys necessaries to connect.
We only inspect database name and Postgres version.

![db_connection_1](https://github.com/Three-Points/dockery/blob/development/project/assets/persistencia_1/db_connection_1.png)

**PostgreSQL v9.6.2**
For upgrade our Postgres version, we modify our docker compose with change version to `postgres:9.6.2`.

```yml
services:
  postgres:
    image: postgres:9.6.2
    container_name: postgres
    # ...
```

Again repeat the steps, for example review our relation with environment variables.

![docker_convert_2](https://github.com/Three-Points/dockery/blob/development/project/assets/persistencia_1/docker_convert_2.png)

If its success, launch our docker compose service:

![docker_compose_up_2](https://github.com/Three-Points/dockery/blob/development/project/assets/persistencia_1/docker_compose_up_2.png)

After it up, review the volume bind:

![docker_volume_inspect_2](https://github.com/Three-Points/dockery/blob/development/project/assets/persistencia_1/docker_volume_inspect_2.png)

Because we download a new Postgres image, we can review the history of images:

![docker_images_2](https://github.com/Three-Points/dockery/blob/development/project/assets/persistencia_1/docker_images_2.png)

Finally, create a new connection and check the new version.

![db_connection_2](https://github.com/Three-Points/dockery/blob/development/project/assets/persistencia_1/db_connection_2.png)