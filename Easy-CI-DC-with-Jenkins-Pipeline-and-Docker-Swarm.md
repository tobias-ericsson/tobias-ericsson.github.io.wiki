Create swarm-1, swarm-2, swarm-3
```
for i in 1 2 3; do                                                                                                                                                                                                                   
   docker-machine create -d virtualbox swarm-$i
done
```

Docker Swarm Visualizer
```
docker service create \
  --name=viz \
  --publish=9001:8080/tcp \
  --constraint=node.role==manager \
  --mount=type=bind,src=/var/run/docker.sock,dst=/var/run/docker.sock \
  dockersamples/visualizer
```
