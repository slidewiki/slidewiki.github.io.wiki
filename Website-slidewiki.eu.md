The website **slidewiki.eu** is hosted at the InfAI in Leipzig, Germany. It consists of several docker images, that will be described below. Since we're using Docker and Docker-Compose, these are the current compose-files:

```
nginx: # Reverse-Proxy webserver that also handls encyrption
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

mail: # This is an smtp server, that handls mail delivery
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
#    - ./SQL\ Dumps:/docker-entrypoint-initdb.d:r
  environment:
    - MYSQL_ROOT_PASSWORD=********
```