# docker restart
```shell
sudo systemctl restart docker
```

# docker compose

```shell
docker-compose up -d
```

# get into container bash

```shell
docker exec -it <mycontainer> bash
```

# list all docker container

```shell
docker ps -a
```

# delete all containers and volumes

```shell
docker rm -vf $(docker ps -aq)
```

# delete all images

```shell
docker rmi -f $(docker images -aq)
```