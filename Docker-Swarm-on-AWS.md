It's possible to create a Docker Swarm cluster on AWS in 10 minutes, by clicking the create button in  
https://cloud.docker.com/swarm/tericsson/swarm/wizard and follow the steps.

After that check cloudformation at https://eu-west-1.console.aws.amazon.com/cloudformation/home

### ssh to manager nodes
```
ssh -i <you key> docker@<manager node ip>
```

### Docker Registry
https://eu-central-1.console.aws.amazon.com/ecs/home
```
pip install --upgrade --user awscli
aws ecr get-login --no-include-email --region eu-west-1
docker login (with data from prev command)
docker build -t devops/skeletor .
docker tag devops/skeletor:latest 333277160558.dkr.ecr.eu-west-1.amazonaws.com/devops/skeletor:latest
docker push 333277160558.dkr.ecr.eu-west-1.amazonaws.com/devops/skeletor:latest
```

On manager node
```
docker pull 333277160558.dkr.ecr.eu-west-1.amazonaws.com/devops/skeletor
docker service create --name skeletor-aws -p 9014:8080 333277160558.dkr.ecr.eu-west-1.amazonaws.com/devops/skeletor   

```

### Resources
* https://docs.docker.com/docker-cloud/cloud-swarm/create-cloud-swarm-aws/
* https://docs.docker.com/docker-for-aws/why/#skip-the-boilerplate-and-maintenance-work
* https://www.youtube.com/watch?v=0j4Qq13w2pc