# Step 1: create a docker container

```bash
# lab03 is my docker host machine name
# home is a docker swarm overlay network

ssh lab03
docker run \
    --privileged -d \
    -h dmdemo \
    --name dmdemo \
    --network home \
    stonezhong/centos_python3
```