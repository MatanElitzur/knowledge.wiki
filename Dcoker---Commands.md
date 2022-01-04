1. **docker run \<Image name\>** --> Start a container if the image does not exist in the local machine will download the image and then create and start the container.
1. **docker run -d \<Image name\>** --> Start a container if the image does not exist in the local machine will download the image and then create and start the container, -d for executing the container in the background
2. **docker run -p 8080:8090 \<Image name\>** --> Start a container and set ports, 8080 is in the local machine where 8090 is inside the container.
2. **docker run \<Continar Id\>** -->
3. **docker run -it alpine sh** --> Start an interactive alpine container and start sh
4. **docker run -it \<Image name\>** --> like the above but start the container in an interactive mode.
5. **docker create \<Image name\>** --> create a container from the image, the container is not running.
6. **docker start \<Continer Id\>** --> start a container.
7. **docker start -a \<Continer Id\>** --> start a container and display the output of the container.
8. **docker ps** --> Display all running containers.
9. **docker ps --all** --> Display all containers that have ever been created on my machine (Also stopped containers that take disk space).
10. **docker system prune** --> remove all stopped containers from my machine (Will free disk space).
11. **docker logs \<Continer Id\>** --> Get the output from a container, for example, if we used the docker start command and we forget the -a the container stopped and we want to see the output.
12. **docker stop \<Continer Id\>** --> Stops the container, and gives time for the process in the container to stop.
13. **docker kill \<Continer Id\>** -->  Stops the container right now.
14. **docker exec -it \<Continer Id\>** --> You can execute a command in a running container, -it allows the container to be interactive. a second process inside a running container. (Container A is running, Container B with exec command and container A Id)
15. **Ctrl + D || Ctrl + C** --> Exit from an interactive continar (container that started with -it).
16. **docker build .** --> Build an Image with a Dockerfile, The dot represents the current location of the Dockerfile, the result is an Image
17. **docker build -t \<Tag name\> .** --> Build an Image with a Dockerfile, The . specifies the directory of files/folders to use for the build, -t for add a name to the image for example: **docker build -t matan/redis:latest .**  (matan - docker id)(redis - Repo/project name)(latest - version) --> To run the new image: **docker run matan/redis** it will run the latest version, equal to **docker run matan/redis:latest**
