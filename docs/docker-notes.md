# Docker Notes — Day 9

## Docker Version
Docker version 29.2.1, build a5c7197
## Hello World Test

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/

## Postgres Container

Command used:
```bash
docker run -d \
  --name pg-prework \
  -e POSTGRES_PASSWORD=prework \
  -p 5432:5432 \
  postgres:15-alpine
  2026-03-04 09:43:57.015 UTC [1] LOG:  database system is ready to accept connections
  ![docker ps](image.png)

  
![ output of: docker stop pg-prework](image-1.png)

![docker restart pg-prework](image-2.png)

![docker logs pg-prework](image-3.png)
