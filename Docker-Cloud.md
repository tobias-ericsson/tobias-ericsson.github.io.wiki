## How to push to Docker Cloud
Using skeletor app and user tericsson as example

First create repo tericsson/skeletor in 
https://cloud.docker.com/swarm/tericsson/repository

```
export DOCKER_ID_USER="tericsson"
docker login
docker build -t skeletor .
docker tag skeletor $DOCKER_ID_USER/skeletor
docker push $DOCKER_ID_USER/skeletor
```

