1. **docker images** --> Display all images
2. **docker run \<ImageName\>** --> Start a container if the image does not exist in the local machine will download the image and then create and start the container.
3. **docker run -d \<ImageName\>** --> Start a container if the image does not exist in the local machine will download the image and then create and start the container, -d for executing the container in the background
  example: docker run -it docker.wdf.sap.corp:51089/bit_ce/ci-docker-node-puppeteer-cf:2.0.0
4. ***docker run -it <IMAGE> /bin/bash*** --> docker run -it bit-ce.int.repositories.cloud.sap/java17-maven-docker:2.1 /bin/bash
5. **docker run -p 8080:8090 \<ImageName\>** --> Start a container and set ports, 8080 is in the local machine where 8090 is inside the container.
6. **docker run \<ContinarId\>** -->
7. **docker run -it \<ImageId\> npm run test** --> Override the CMD["npm","run","start"] command with npm run test after container starts.
8. **docker run \<ImageId\> npm run test -- --caverage** --> Rub the docker and display the coverage of the tests
9. **docker run -it alpine sh** --> Start an interactive alpine container and start sh
10. **docker run -it \<ImageName\>** --> like the above but start the container in an interactive mode.
11. **docker run -p 8080:8090 -v /app/node_modules -v $(pwd):/app \<ImageName OR ImageID\>** --> Start a container, -v for volume $(pwd) the current directory in local machine to map to the app directory in the container. (This is good for edit the code content in the container while the container is running) -v /app/node_modules --> is bookmarking the volume. Because in our local machine there is now node_modules directory, this directory is been built during the container with the npm install command and we want to node_modules to be a place holder inside the container so don't map this folder.
12. **docker run -it -v $(pwd):/app ruby:2.3 sh** --> run docker -it (interactive) -v (volume $(pwd) the current directory in local machine to map to the app), ruby:2.3 (Image name), sh (run command in containar)
13. **docker create \<ImageName\>** --> create a container from the image, the container is not running.
14. **docker start \<ContinerId\>** --> start a container.
15. **docker start -a \<ContinerId\>** --> start a container and display the output of the container.
16. **docker ps** --> Display all running containers.
17. **docker ps --all** --> Display all containers that have ever been created on my machine (Also stopped containers that take disk space).
18. **docker system prune** --> remove all stopped containers from my machine (Will free disk space).
19. **docker logs \<ContinerId\>** --> Get the output from a container, for example, if we used the docker start command and we forget the -a the container stopped and we want to see the output.
20. **docker stop \<ContinerId\>** --> Stops the container, and gives time for the process in the container to stop.
21. **docker kill \<ContinerId\>** -->  Stops the container right now.
22. **docker exec -it \<ContinerId\>** /bin/bash --> You can execute a command in a running container, -it allows the container to be interactive. a second process inside a running container. (Container A is running, Container B with exec command and container A Id)
23. **Ctrl + D || Ctrl + C** --> Exit from an interactive continar (container that started with -it).
24. **docker build .** --> Build an Image with a Dockerfile, The dot represents the current location of the Dockerfile, the result is an Image
25. **docker build -t \<Tag name\> .** --> Build an Image with a Dockerfile, The . specifies the directory of files/folders to use for the build, -t for add a name to the image for example: **docker build -t matan/redis:latest .**  (matan - docker id)(redis - Repo/project name)(latest - version) --> To run the new image: **docker run matan/redis** it will run the latest version, equal to **docker run matan/redis:latest**
26. **docker build -f Dockerfile.dev .** --> Build an Image with a specific Dockerfile path/name, The dot represents the current location of the Dockerfile, the result is an Image
27. **docker attach <ContinerId>** --> This allows you to view its ongoing output or to control it interactively
## Example of build and tag
28. docker build -t docker-terraform1.5.7-cf . --> The name of the tag is docker-terraform1.5.7-cf
## Upload to Artifactory:
29. docker tag docker-terraform1.5.7-cf bit-ce.int.repositories.cloud.sap/docker-terraform-cf/docker-terraform1.5.7-cf:latest
30. docker login bit-ce.int.repositories.cloud.sap
31. docker push bit-ce.int.repositories.cloud.sap/docker-terraform-cf/docker-terraform1.5.7-cf:latest
## Call from Jenkins
32. bit-ce.int.repositories.cloud.sap/docker-terraform-cf/docker-terraform1.5.7-cf:latest
## Clean
33. docker system prune -a --> Remove all stopped containers and network not used and images without containers and all build cache
![image](https://github.com/MatanElitzur/knowledge/assets/5338745/3c597293-186c-42e8-8e0a-ecb7ed770c3e)
34. ** docker build --no-cache --platform linux/amd64 -t  \<ImageName\> . **   --> This specifies the platform for the image. In this case, the image will be built for the x86-64 (AMD64) architecture running Linux.
