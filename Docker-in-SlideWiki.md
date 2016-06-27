We are using docker as our main packaging mechanism and to run SlideWiki as an application. This guide will lead you on your way to a SlideWiki Docker expert.

In case you're experiencing that this guide isn't enough to work properly, please do a proper tutorial on docker and docker-compose in order to work like an expert with these tools. This guide will not replace a basic docker tutorial!

### Let's keep it easy and use docker-compose

[Docker-Compose](https://docs.docker.com/compose/overview/) is an orchestration tool that uses a config file to manage several docker-containers (like start, stop, scale, ...). Use the docker-compose yaml file provided in the Google Drive Developers Corner folder (location will change in the future) with the following commands: 

```
# Bring the whole system up (platform.localhost)
docker-compose -f ./docker-compose-slidewiki-all.yml up -d
# Status of the system
docker-compose -f ./docker-compose-slidewiki-all.yml ps
# Logs of the system
docker-compose -f ./docker-compose-slidewiki-all.yml logs
# Stop the whole system
docker-compose -f ./docker-compose-slidewiki-all.yml stop
# Remove all stopped containers
docker-compose -f ./docker-compose-slidewiki-all.yml rm
```

You can also control specific containers with docker-compose by mentioning their names as the last arguments. If you want to use your own images instead of images from dockerhub, you have to exchange the `image: slidewiki/xyz` with `build: /path/to/your/dockerfile` inside the yaml file. If you want to use docker-compose in more complex scenarios, have a look at the [documentation page](https://docs.docker.com/compose/overview/).

### Work with specific containers

You can work with just a few containers by using raw docker commands instead of docker-compose. To run a service, you need either two containers running - a MongoDB and an NGinx Reverse-Proxy - or a public port mapping of your container and a MongoDB. For the **first alternative**:

```
docker run -d --name mongodb mongo
docker run -d -p 80:80 -p 443:443 -v /var/run/docker.sock:/tmp/docker.sock:ro jwilder/nginx-proxy
```

In case you want to configure these containers for more elaborated use cases, head over the the [mongodb](https://hub.docker.com/_/mongo/) and [nginx-proxy](https://hub.docker.com/r/jwilder/nginx-proxy/) documentation pages.

As soon as these containers are up, you can start your desired service. All of our images need some environment variables, that are listed beneath.

* For any microservice:
 * APPLICATION_PORT - port the application is running at. Default: 3000 --> Always (!) use port 80 if behind the NGinx
 * DATABASE_PORT - port of the Database. Default: 
 * VIRTUAL_HOST - needed by NGinx to do the routing
* Slidewiki/platform specific
 * PORT instead of APPLICATION_PORT - same as above

```
docker run -d -e DATABASE_PORT=27017 -e APPLICATION_PORT=80 -e VIRTUAL_HOST=deckservice.localhost --link mongodb slidewiki/deckservice

and for the platform

docker run -d -e PORT=80 -e VIRTUAL_HOST=platform.localhost slidewiki/platform
```

For the **second alternative** (with port mapping), first start the MongoDB container (as described above) and then:
```
docker run -d -e DATABASE_PORT=27017 -p 80:3000 --link mongodb slidewiki/deckservice
```

to start your desired application on port 80 of your host system. The application inside the container starts by default on port 3000.

Remember to change the service URLs inside the platform to match your local machine!

If you want to run your local images instead of the images from dockerhub, first build your image and then use the image name in the `docker run` command.

```
docker build -t fancy_name /path/to/dockerfile
docker run -d -e DATABASE_PORT=27017 -e APPLICATION_PORT=80 -e VIRTUAL_HOST=fancyname.localhost --link mongodb fancy/name
```

Some commonly used docker commands (see docker help on the command-line for proper usage):
```
# Build an image
docker build
# Start an image as a container
docker start
# Show running/stopped containers
docker ps [-a]
# Stop a container
docker stop
# Remove a container
docker rm
# Remove an image
docker rmi
```

In case these commands aren't enough for your purposes, head over to the [docker documentation](https://docs.docker.com/engine/understanding-docker/) or search for a proper tutorial on google.