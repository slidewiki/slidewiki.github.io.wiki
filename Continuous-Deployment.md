Our deployment process is fully automated in three stages through [Snap-CI](https://orca.snap-ci.com/). Whenever a developer pushes changes to one of the registered [Github repos]()https://github.com/slidewiki, [Continuous Integration](https://github.com/slidewiki/slidewiki.github.io/wiki/Continuous-Integration) (CI) and CD is triggerd. Given that CI ends without errors, deployment to the experimental environment will run.

### What’s running on the experimental server: ###

Our whole infrastructure is based on [Docker](https://www.docker.com/). We’re running a [MongoDB](https://www.mongodb.com/) and [Nginx Reverse-Proxy Server](http://nginx.org/en/) as Docker containers, as well as all those services we are developing.

#### Nginx Reverse-Proxy Server: ####
We’re using a Docker container provided by JWilder called [jwilder/nginx-proxy](https://hub.docker.com/r/jwilder/nginx-proxy/). This is an automated nginx that is listening for other containers containing an environment variable called **VIRTUAL_HOST**. Whenever such a container is found, the nginx container will trigger a configuration renewal of the nginx configuration. In the end, the new container will be registered under the specified subdomain in **VIRTUAL_HOST** and all incoming requestes will be rerouted. This also supports service scaling, given that a second service with the same subdomain is started.

How WE started this image (it's running statically):
```
docker run -d --restart="always" -p 80:80 -v /var/run/docker.sock:/tmp/docker.sock:ro jwilder/nginx-proxy
```

Did you notice that we havn't touched the Nginx configuration a single time? That's really great and makes things very simple.
#### MongoDB ####
We're using MongoDB as our main database, that is also containerized by this [image](https://hub.docker.com/_/mongo/).

How WE started this image (it's running statically):
```
docker run -d --restart="always" --name mongodb mongo
```
Did you notice that we haven't bound any ports to the container? That's intended!

#### Our Services ####
We will run a lot of different services, for example the [slidewiki-platform](https://github.com/slidewiki/slidewiki-platform) and the [deck-service](https://github.com/slidewiki/deck-service). CD is, like I said earlier, handled through Snap-CI. Snap-CI is basically building a docker image and subsequently pushing this image to our [DockerHub organization](https://hub.docker.com/search/?isAutomated=0&isOfficial=0&page=1&pullCount=0&q=slidewiki&starCount=0). In the next stage, a bash script runs on our target server. This script pulls the new image, stops the currently running container and starts the container based on the new image - so remember to build them stateless!. 

The script looks like this:
```
#!/bin/bash

docker-compose pull # pull new image
docker-compose stop # stop the running container
echo y | docker-compose rm # remove the stopped container
docker-compose up -d # start a new container based on the pulled image
docker rmi $(docker images | grep "<none>" | awk "{print \$3}") # remove all unnecessary images
```

We're using docker-compose here, because it allows us to specify the container configuration in a file like [this](https://github.com/slidewiki/deck-service/blob/master/docker-compose.yml) that looks like:

```
service:
  image: slidewiki/deckservice
  restart: always
  expose:
    - "80"
  external_links:
    - mongodb
  environment:
    - APPLICATION_PORT=80
    - DATABASE_PORT=27017
    - VIRTUAL_HOST=deckservice.185.101.156.130.xip.io
```

Here you'll find all those needed environment variables, as well as the linkage to the database.

Whenever we’re certain that a service reached a good quality level, it will be published (by a click on a button) to our beta environment. Same process as before. Just have a look at the next picture to get an impression:

![Deployment Environments](https://raw.githubusercontent.com/slidewiki/slidewiki.github.io/master/assets/images/Deployment%20Environments.png)

### Do we got an infrastructure picture?###

Of Course we have one:

![Deployment structure](https://raw.githubusercontent.com/slidewiki/slidewiki.github.io/master/assets/images/Deployment.png)

### Why all this docker overhead? ###
Because it's sandboxing applications AND we can exchange the deployment server in less then 30 minutes. To do this:

1. Install Docker and docker-compose to the new server
2. Start the Nginx Reverse-Proxy and Mongodb containers
3. Exchange the deployment URL inside Snap-CI (keep an eye on authentification)
4. Grab a cold beer. Your done!

## Future Plans ##

* Automatic deployment to three environments: experimental, beta, stable 
  * deployment to beta and stable have to be manually triggered
* Convert deployment method to docker daemon over network (currently done by ssh)
  * no ssh access needed at all
* Enable HTTPS with subdomain certificates or one certificate
  * Let's encrypt is suitable for multiple certificates
  * automatic certificate creation while deploying