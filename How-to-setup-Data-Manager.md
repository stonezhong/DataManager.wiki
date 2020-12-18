* [Step 1: create a docker container](#Step-1-create-a-docker-container)

# Step 1: create a docker container

```bash
# lab04 is my docker host machine name
# home is a docker swarm overlay network
# It gives the container a big disk mounted at /mnt/DATA_DISK

ssh lab04
docker run \
    --privileged -d \
    -h dmdemo \
    --name dmdemo \
    --network home \
    -v /mnt/DATA_DISK/docker/containers/dmdemo:/mnt/DATA_DISK \
    stonezhong/centos_python3
```
Now let's update the OS:
```
docker exec -it dmdemo bash
yum update
^D
docker stop dmdemo
docker start dmdemo
```