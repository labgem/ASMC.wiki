The asmc image is used to create a container with ASMC and all its dependencies installed inside an Ubuntu environment.

# Get the image

```
docker pull labgem/asmc
```

# Create, start and go into the container shell's

```
docker create -u ubuntu --name asmc asmc
docker start asmc
docker exec -it asmc bash
```

or in a single command:

```
docker run -it -u ubuntu --name asmc asmc
```

If you forget the `-u ubuntu` option, you will need to use the following command to change users inside the container: `su ubuntu`.

# Usages

ASMC is then used as in any Linux environment, see this page: [Usages](https://github.com/labgem/ASMC/wiki/Usages). To exit the container uses `exit` or CTRL+D

# Import and export data

The `docker cp` command copies files between the container and a local system. This command is to be executed in a shell outside the container while the container is running. Either files or directories can be copied.

For more detailed data management, please refer to [https://docs.docker.com/engine/storage/volumes](For more detailed data management, please refer to https://docs.docker.com/engine/storage/volumes)

## Local system to container

```
docker cp <path_to_data> asmc:/home/ubuntu/
```

## Container to local system

```
docker cp asmc:/home/ubuntu/<path_to_data> <local_path>
```
