## ℹ️ Overview
> Realizar un Docker Compose que sea capaz de levantar el servicio de Node realizado en la
práctica anterior, construyendo el mismo con el propio Docker Compose, no usando una imágen
ya existente. Este servicio deberá incluir un Bind Mount, que permita alterar el contenido del
archivo `index.js`.

El contenido de este ejercicio deberá ser la carpeta conteniendo el Dockerfile, el código de node,
así como el `docker-compose.yml`.

## 📚 Documentation

### Build and Publish Docker Image

In this practice, we will create am image.
For that, it's necessary a DockerFile and source directory to build an image.

```Dockerfile
FROM node:16

WORKDIR /server

COPY package-lock.json package.json ./

COPY index.js ./

RUN npm install --omit=dev

CMD [ "npm", "start" ]
```

Here, we already a file so exec `docker build` with tag `rorem/helloworld`:

![docker_build](https://github.com/Three-Points/dockery/blob/development/project/assets/docker-compose_1/docker_build.png)

Of same way, publish an image to DockerHube to exec `docker push`:

![docker_push](https://github.com/Three-Points/dockery/blob/development/project/assets/docker-compose_1/docker_push.png)

![docker_hub](https://github.com/Three-Points/dockery/blob/development/project/assets/docker-compose_1/docker_hub.png)

### Docker Compose

After successful previous process, we can use our new image of server (Dockerization) and define a new container service:

```yml
services:
  node:
    image: rorem/helloworld
    container_name: hello-world
    ports:
      - ${PORT}:${PORT}
    expose:
      - ${PORT}
    environment:
      - NAME
      - PORT
      - SERVER_URL
```

Then, launch our services to exec `docker compose up`:

![docker_compose_up](https://github.com/Three-Points/dockery/blob/development/project/assets/docker-compose_1/docker_compose_up.png)
![hello_world_default](https://github.com/Three-Points/dockery/blob/development/project/assets/docker-compose_1/hello_world_default.png)

### Custom Output

Sometimes, we need to create a custom server but not a new image. So, we need to build a new version of our server and create a directory release, ex. `dist`.

We will simulate a build process and create a new distribution directory with a custom index file:

```js
import express from 'express'

const server = express();

server.set('port', process.env.PORT || 8080)
server.set('url', process.env.SERVER_URL || 'http://localhost:8080')

server.get('/', (req, res) => {
    const name = process.env.NAME || 'World';
    res.send(`Hi, ${name}! 👋`);
});

server.listen(server.get('port'), () => {
    console.log(`⬢ helloworld - ${server.get('url')}`);
});
```

Finally, we bind a new volume of data in `docker-compose.yml` definition.

> **Note.**
> Because we only change the index file, the volume will point to index.

```yml
services:
  node:
    image: rorem/helloworld
    container_name: hello-world
    ports:
      - ${PORT}:${PORT}
    expose:
      - ${PORT}
    environment:
      - NAME
      - PORT
      - SERVER_URL
    volumes:
      - ./dist/index.js:/server/index.js
```

To launch our server with `docker compose up`:

![hello_world_custom](https://github.com/Three-Points/dockery/blob/development/project/assets/docker-compose_1/hello_world_custom.png)