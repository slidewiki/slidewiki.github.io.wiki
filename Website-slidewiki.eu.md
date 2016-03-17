The website **slidewiki.eu** is hosted at the InfAI in Leipzig, Germany. It consists of several [Docker](https://www.docker.com/) images, that will be described below. Since we're using [Docker](https://www.docker.com/) and [Docker-Compose](https://docs.docker.com/compose/), these are the current compose-files:

```
nginx: # Reverse-Proxy webserver that also handles encryption
  image: jwilder/nginx-proxy
  restart: always
  ports:
    - 80:80
    - 443:443
  volumes:
    - /var/run/docker.sock:/tmp/docker.sock:ro
    - /path/to/certs:/etc/nginx/certs:ro
    - /etc/nginx/vhost.d
    - /usr/share/nginx/html

letsencrypt: # This is a companion container to nginx, that automates certificate lifecycle
  image: jrcs/letsencrypt-nginx-proxy-companion
  volumes:
    - /var/run/docker.sock:/var/run/docker.sock:ro
    - /path/to/certs:/etc/nginx/certs
  volumes_from:
    - nginx
```

```
wordpress: # This is the actual wordpress container
  image: wordpress:4
  restart: always
  environment:
    - VIRTUAL_HOST=slidewiki.eu # used by nginx
    - LETSENCRYPT_HOST=slidewiki.eu # used by letsencrypt
    - LETSENCRYPT_EMAIL=meissner@informatik.uni-leipzig.de # used by letsencrypt
  links:
    - db:mysql
    - mail:mail
  expose:
    - "80"

mail: # This is an smtp server, that handles mail delivery
  image: hectane/hectane
  restart: always
  volumes:
    - ./hectane:/data
  environment:
    - USERNAME=********
    - PASSWORD=********
    - DISABLE_SSL_VERIFICATION=1

db: # This is the actual Database, that stores everything
  image: mariadb:10
  restart: always
  volumes:
    -  ./Database:/var/lib/mysql:rw
  environment:
    - MYSQL_ROOT_PASSWORD=********
```

Basically, we use an automated [nginx container](https://hub.docker.com/r/jwilder/nginx-proxy/) that has a [companion container](https://hub.docker.com/r/jrcs/letsencrypt-nginx-proxy-companion/) that handles the whole certificate lifecycle. The [wordpress container](https://hub.docker.com/_/wordpress/) itself has 3 important environment variables declared. **VIRTUAL_HOST** is used by the nginx container, to automate nginx configuration creation. **LETSENCRYPT_** is used by the companion container to declare who is responsible for certificates and which url shall be secured by HTTPS. When the wordpress container is started without the **LETSENCRYPT_** variables, it would default to http instead of https.
In the end, we never ever need to touch the nginx configuration manually or handle TLS certificate creation and lifecylce by ourself. Everything is done automatically.

In order to use [hectane](https://hub.docker.com/r/hectane/hectane/) as an smtp server, the hectane plugin has to be installed in wordpress.