1. **docker run \<Image name\>** --> Start a container, if the image does not exist in the local machine will download the image and then create and start the container.
2. **docker run -it alpine sh** --> Start an interactive alpine container and start sh 
3. **docker run -it \<Image name\>** --> like the above but start the container in an interactive mode.
4. **docker create \<Image name\>** --> create a container from the image, the container is not running.
5. **docker start \<Continer Id\>** --> start a container.
6. **docker start -a \<Continer Id\>** --> start a container and display the output of the container.
7. **docker ps** --> Display all running containers.
8. **docker ps --all** --> Display all containers that have ever been created on my machine (Also stopped containers that take disk space).
9. **docker system prune** --> remove all stopped containers from my machine (Will free disk space).
10. **docker logs \<Continer Id\>** --> Get the output from a container, for example, if we used the docker start command and we forget the -a the container stopped and we want to see the output.
11. **docker stop \<Continer Id\>** --> Stops the container, and gives time for the process in the container to stop.
12. **docker kill \<Continer Id\>** -->  Stops the container right now.
13. **docker exec -it \<Continer Id\>** --> You can execute a command in a running container, -it allows the container to be interactive.
14. **Ctrl + D || Ctrl + C** --> Exit from an interactive continar (container that started with -it).
15. **docker build .** --> Build an Image with a Dockerfile, The dot represents the current location of the Dockerfile, the result is an Image
16. **docker build -t \<Tag name\> .** --> Build an Image with a Dockerfile, The . specifies the directory of files/folders to use for the build, -t for add a name to the image for example: **docker build -t matan/redis:latest .**  (matan - docker id)(redis - Repo/project name)(latest - version) --> To run the new image: **docker run matan/redis** it will run the latest version, equal to **docker run matan/redis:latest**
