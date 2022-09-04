## ℹ️ Overview
> Instalar un contenedor con la imagen de la Práctica 1, usando un bind mount para ser capaz de cambiar el texto que salga por pantalla por un mensaje diciendo el nombre del alumno.

Debido a la cache de Node, dependiendo de la forma que se haya preparado el servidor,
es posible que no se refresque al momento la web.

En dicho caso hay dos alternativas para comprobarlo:
- Inspeccionar el contenedor, viendo el cambio.
- Usar algún complemento de node como "nodemon", para ser capaz de escuchar cambios al momento.

La entrega de este ejercicio debe ser compuesta por las capturas de:

- Lanzamiento del docker
- Salida de `docker volume inspect <container>`
- Captura de imagen del display de pantalla del servicio web

## 📚 Documentation

### NodeJS and Express

First, we create a file named as `index.js`. In this file, we describe a server of NodeJS and define an endpoint to retrieve a greeting, ex. _Hello World_.

```JS
import express from 'express'

const server = express();

server.set('port', process.env.PORT || 8080)
server.set('url', process.env.SERVER_URL || 'http://localhost:8080')

server.get('/', (req, res) => {
    const name = process.env.NAME || 'World';
    res.send(`Hello ${name}! 👋`);
});

server.listen(server.get('port'), () => {
    console.log(`⬢ helloworld - ${server.get('url')}`);
});
```

Initializing a NodeJS application, add the script to run as `start`:

```JSON
{
  "name": "helloworld",
  "description": "Introduction to Containers and Orchestration",
  "version": "0.1.0",
  "main": "index.js",
  "scripts": {
    "start": "node index.js"
  },
  "engines": {
    "node": ">= 12.0.0"
  },
  "type": "module",
  "author": "@roremDev",
  "dependencies": {
    "express": "4.17.1"
  }
}
```

> **Note.**
> All NodeJS application needs a `package.json` and, for this project, we add core dependency of express.

To run our server, we exec the command `npm run start` or `npm start`:

![npm_start_world](https://github.com/Three-Points/dockery/blob/development/project/assets/persistencia_2/npm_start_world.png)

![hello_world_node](https://github.com/Three-Points/dockery/blob/development/project/assets/persistencia_2/hello_world_node.png)

To give a data dynamically to simulate some environments, NodeJS can receive data as environment variables. For that, we can define your main keys, ex. `PORT`, `SERVER_URL` or `NAME` as command line.

> **Note.**
> It's possible to add runtime execution through `dot-env` dependency and `.env` file.

Update variables in `package.json`:

```JSON
{
  "name": "helloworld",
  "description": "Introduction to Containers and Orchestration",
  "version": "0.1.0",
  "main": "index.js",
  "scripts": {
    "start": "NAME=Emmanuel node index.js"
  },
  "engines": {
    "node": ">= 12.0.0"
  },
  "type": "module",
  "author": "@roremDev",
  "dependencies": {
    "express": "4.17.1"
  }
}
````

Then, executing the command `npm run start` or `npm start`:

![npm_start_user](https://github.com/Three-Points/dockery/blob/development/project/assets/persistencia_2/npm_start_user.png)

![hello_user_node](https://github.com/Three-Points/dockery/blob/development/project/assets/persistencia_2/hello_user_node.png)

### DockerFile and Docker Compose

The previous section is worth to start all the projects using NodeJS. The inconvenient starts when you try to transport your applications or deploy in specific environment for operations, ex. Production or Staging.

For this reason, we create a DockerFile:

```DockerFile
FROM node:16

WORKDIR /server

COPY package-lock.json package.json ./

COPY index.js ./

RUN npm install --omit=dev

CMD [ "npm", "start" ]
```

And mix with `docker-compose.yml` file:

```yml
services:
  node:
    build: .
    container_name: hello-world
    ports:
      - ${PORT}:${PORT}
    expose:
      - ${PORT}
    environment:
      - PORT
      - SERVER_URL
```

> **Note.**
> This project already works with `.env` file to give specific behavior.

To convert our Docker and our environment variables to launch, we exec `docker convert`:

![docker_convert_world](https://github.com/Three-Points/dockery/blob/development/project/assets/persistencia_2/docker_convert_world.png)

If is success, we launch our service with `docker compose up`:

![hello_world_docker](https://github.com/Three-Points/dockery/blob/development/project/assets/persistencia_2/hello_world_docker.png)

And in the same way, update our variables to return other response.
After to update our variables and exec `docker convert`:

![docker_convert_user](https://github.com/Three-Points/dockery/blob/development/project/assets/persistencia_2/docker_convert_user.png)

And up our service, `docker compose up`:

![docker_up_world](https://github.com/Three-Points/dockery/blob/development/project/assets/persistencia_2/docker_up_world.png)
![hello_user_docker](https://github.com/Three-Points/dockery/blob/development/project/assets/persistencia_2/hello_user_docker.png)