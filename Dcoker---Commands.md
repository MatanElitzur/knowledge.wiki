1. **docker run <Image name>** --> Start a container, if the image does not exist in the local machine will download the image and then create and start the container
2. **docker create <Image name>** --> create a container from the image, the container is not running.
3. **docker start <Continer Id>** --> start a container
3. **docker start -a <Continer Id>** --> start a container and display the output of the container
4. **docker ps** --> Display all running containers.
5. **docker ps --all** --> Display all containers that have ever been created on my machine (Also stopped containers that take disk space).
6. **docker system prune** --> remove all stopped containers from my machine (Will free disk space)
7. **docker logs <Continer Id>** --> Get the output from a container, for example, if we used the docker start command and we forget the -a the container stopped and we want to see the output
