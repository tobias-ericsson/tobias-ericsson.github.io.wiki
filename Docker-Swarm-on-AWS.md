It's possible to create a Docker Swarm cluster on AWS in 10 minutes, by clicking the create button in  
https://cloud.docker.com/swarm/tericsson/swarm/wizard and follow the steps.

After that check cloudformation at https://eu-west-1.console.aws.amazon.com/cloudformation/home

### ssh to manager nodes
```
ssh -i <you key> docker@<manager node ip>
```

### Resources
* https://docs.docker.com/docker-cloud/cloud-swarm/create-cloud-swarm-aws/
* https://docs.docker.com/docker-for-aws/why/#skip-the-boilerplate-and-maintenance-work
* https://www.youtube.com/watch?v=0j4Qq13w2pc