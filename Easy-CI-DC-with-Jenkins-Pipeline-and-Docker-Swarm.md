#### Create swarm-1, swarm-2, swarm-3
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

#### Docker Swarm Visualizer
```
docker service create \
  --name=viz \
  --publish=9001:8080/tcp \
  --constraint=node.role==manager \
  --mount=type=bind,src=/var/run/docker.sock,dst=/var/run/docker.sock \
  dockersamples/visualizer
```
#### Jenkins
```
docker service create --name jenkins --reserve-memory 300m -p 9002:8080 -p 50000:50000 --mount "type=bind,source=$PWD/docker/jenkins,target=/var/jenkins_home" jenkins:alpine 

cat docker/jenkins/secrets/initialAdminPassword
```
install plugins
create admin user (admin:admin)
install plugin = Self-Organizing Swarm Plug-in Modules

```
docker service create --name jenkins-agent -e COMMAND_OPTIONS="-master http://$JENKINS_IP -username admin -password admin -labels 'docker' -executors 5" vfarcic/jenkins-swarm-agent 
```

