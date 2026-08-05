

# zeitgeist/docker-bcompare

[Beyond Compare 4](http://www.scootersoftware.com/) en un contenedor Docker.

## Requisitos

* [Docker](https://www.docker.com/) 1.6+ (las versiones anteriores pueden funcionar correctamente, pero no las he probado)
* Un socket X11

## Instalación

Obtenga la [imagen confiable en Docker Hub](https://registry.hub.docker.com/u/zeitgeist/docker-bcompare/):

```bash
$ docker pull zeitgeist/docker-bcompare
```

o descargue y compile el código fuente usted mismo desde GitHub:

```bash
$ git clone https://github.com/alexzeitgeist/docker-bcompare.git
$ cd docker-bcompare
$ docker build -t zeitgeist/docker-bcompare .
```

## Uso

```bash
$ docker run --rm \
  -v /tmp/.X11-unix:/tmp/.X11-unix:ro \
  -e DISPLAY=unix$DISPLAY \
  zeitgeist/docker-bcompare
```

Con almacenamiento persistente para trabajar con archivos en el host:

Cree una carpeta en el host, por ejemplo, ${HOME}/bcompare. Luego montela de la siguiente manera:

```bash
$ docker run --rm \
  -v /tmp/.X11-unix:/tmp/.X11-unix:ro \
  -e DISPLAY=unix$DISPLAY \
  -v "${HOME}/bcompare":"/home/user" \
  zeitgeist/docker-bcompare
```
