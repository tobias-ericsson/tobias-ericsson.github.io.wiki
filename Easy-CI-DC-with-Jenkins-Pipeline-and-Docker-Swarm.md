Create swarm-1, swarm-2, swarm-3
```
for i in 1 3; do                                                                                                                                                                                                                   
   docker-machine create -d virtualbox swarm-$i
done

eval $(docker-machine env swarm-1) 
docker swarm init --advertise-addr $(docker-machine ip swarm-1) 
JOIN_TOKEN=$(docker swarm join-token -q manager)
eval $(docker-machine env swarm-2) 
docker swarm join --token $JOIN_TOKEN \ 
   --advertise-addr $(docker-machine ip swarm-2) \ 
   $(docker-machine ip swarm-1)  
JOIN_TOKEN=$(docker swarm join-token -q worker)
eval $(docker-machine env swarm-3)
docker swarm join --token $JOIN_TOKEN \ 
   --advertise-addr $(docker-machine ip swarm-3) \ 
   $(docker-machine ip swarm-1) 
eval $(docker-machine env swarm-1)
docker node ls
```

```
IP_ADDR=$(hostname -I | awk -F" " '{print $1}')
docker swarm join --token $JOIN_TOKEN --advertise-addr $IP_ADDR $(docker-machine ip swarm-1)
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
Jenkins
```
docker service create --name jenkins --reserve-memory 300m -p 9002:8080 -p 50000:50000 -e JENKINS_OPTS="--prefix=/jenkins" --mount "type=bind,source=$PWD/docker/jenkins,target=/var/jenkins_home" jenkins:alpine 

docker service create --name jenkins --reserve-memory 300m -p 9002:8080 -p 50000:50000 jenkins:alpine

docker exec -i -t e08c35c6b799 /bin/bash
cat /var/jenkins_home/secrets/initialAdminPassword
```
