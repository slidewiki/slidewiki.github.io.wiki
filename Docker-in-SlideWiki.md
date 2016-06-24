We are using docker as our main packaging mechanism and to run SlideWiki as an application. This Guide will lead you on your way to a SlideWiki Docker expert.

### Let's keep it easy and use docker-compose

[Docker-Compose](https://docs.docker.com/compose/overview/) is an orchestration tool that uses a config file to manage several docker-containers (like start, stop, scale, ...). Use the docker-compose yaml file provided in the Google Drive Developers Corner folder with the following commands: 

```
# Bring the whole system up (platform.localhost)
docker-compose -f ./docker-compose-slidewiki-all.yml up -d
# Status of the system
docker-compose -f ./docker-compose-slidewiki-all.yml ps
# Stop the whole system
docker-compose -f ./docker-compose-slidewiki-all.yml stop
# Remove all stopped containers
docker-compose -f ./docker-compose-slidewiki-all.yml rm
```

You can also control specific containers with docker-compose by mentioning their names as the last arguments. If you want to use docker-compose in more complex scenarios, have a look at the [documentation page](https://docs.docker.com/compose/overview/).

