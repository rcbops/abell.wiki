Installing with Docker
-------------
Install [Docker](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-16-04) and [Docker Compose](https://www.digitalocean.com/community/tutorials/how-to-install-docker-compose-on-ubuntu-16-04).

cd into the top abell directory and run:

```
  $ sudo docker-compose build
  $ sudo docker-compose up
```
This will launch 2 containers and look something like this:

```
$ sudo docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                      NAMES
47cde2757ee8        abell_app           "/bin/sh -c 'pytho..."   52 seconds ago      Up 51 seconds                                  abell_app_1
d2794defee41        mongo:latest        "docker-entrypoint..."   53 seconds ago      Up 51 seconds       0.0.0.0:27017->27017/tcp   abell_db_1
```
